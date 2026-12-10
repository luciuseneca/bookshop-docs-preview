# Заказы и оплата Stripe

## Возможности

Авторизованный покупатель выбирает книги в корзине, оформляет заказ и платит картой на странице Stripe Checkout. API также умеет оформить всю актуальную корзину отдельным запросом. Магазин рассчитывает цену по каталогу, резервирует экземпляры до завершения оплаты и даёт продолжить оформление того же заказа после сбоя. Покупатель может открыть страницу заказа и проверить состояние оплаты.

## Сквозной сценарий (E2E)

- `checkout()` на странице `/cart` собирает выбранные позиции. `BuyBooks` проверяет покупателя и остатки, затем фиксирует заказ, платёж и резерв в PostgreSQL (реляционная БД). `BuyCart` передаёт в тот же сценарий снимок строк корзины.
- `CreateOrderCheckout` читает сохранённые параметры платежа и вызывает `StripeCheckoutGateway`. Шлюз создаёт Stripe Checkout Session (платёжная сессия Stripe) и возвращает ссылку для браузера.
- `stripe_webhook_router` проверяет подпись Stripe. `ReconcileOrderCheckout` сопоставляет событие с локальной записью и переводит платёж и заказ в новое состояние. Он же принимает результат фоновой проверки Stripe API.
- `CustomerOrderCheckout` отдаёт состояние оплаты владельцу. `ProcessPaymentJobs` обрабатывает подтверждённую покупку после коммита, включая обновление рекомендаций и, для отдельного API корзины, удаление купленных строк.

Пример. Покупатель `user_id=42` выбирает **2 экземпляра** книги `book_id=17` «Лунный атлас». В каталоге есть 5 экземпляров, цена — `20.00 USD`, скидка — `10%`. У покупателя пока нет других заказов в ожидании оплаты. Пусть операция создаёт заказ `501` и платёж `901`. Идентификаторы и цена учебные, `USD` взят из `.env.example`.

1. **Браузер фиксирует состав покупки и ключ попытки.** `checkout()` берёт `book_id` и `quantity` из выбранной строки, генерирует ключ из 16 случайных байт и сохраняет `checkoutIntent` (JS-объект с ключом, массивом позиций и впоследствии номером заказа) в `sessionStorage` (хранилище вкладки). `apiFetch` отправляет запрос с `Authorization: Bearer …` и `Idempotency-Key: 6fe5b9e8776f475a99174bc2e386a1d9`. При сетевом сбое повтор берёт сохранённые ключ и позиции.

   | Точка входа | Откуда берутся позиции |
   | --- | --- |
   | Страница `/cart`, `POST /api/orders` | `purchase_books_router` получает `{"items":[{"book_id":17,"quantity":2}]}` (JSON-объект), проверенный `OrderCreateREQT` (модель Pydantic). `auth_customer` извлекает `sub=42` из access JWT. Обработчик вызывает `BuyBooks.buy(user_id=42, order_data=data, idempotency_key=…)`. |
   | `POST /api/orders/from-cart` | `BuyCart.buy(user_id=42, idempotency_key=…)` передаёт в `BuyBooks.buy` функцию `load_cart_items`. Для нового заказа `CartSQLAlchemyRepository.get_checkout_items(user_id=42)` читает всю корзину и возвращает `CheckoutItemDTO` (dataclass для каждой строки) с `book_id`, `quantity`, `source_cart_item_id` и `source_cart_item_version`. |

2. **Сервер резервирует книги и сохраняет цену в одной транзакции.** `checkout_request_fingerprint(order_data, payment_method)` считает SHA-256 по методу оплаты `card` и отсортированным парам `(book_id, quantity)`. Для `/from-cart` вместо списка в отпечатке используется `None`: купленные строки фиксируются при первом оформлении. `BuyBooks` открывает `SQLAlchemyTransaction.root()` и вызывает `OrderSQLAlchemyRepository.lock_checkout_intent(42, idempotency_key)` и `get_by_checkout_intent(42, idempotency_key)`. Блокировка PostgreSQL сериализует запросы по этому ключу до коммита. Совпадающий отпечаток возвращает тот же заказ с его текущим состоянием. Другой состав под тем же ключом приводит к ошибке `checkout_idempotency_conflict`.

   Для нового заказа `CustomerSQLAlchemyREPO.get_by_id_for_checkout(42)` блокирует строку покупателя, а `BuyBooks` проверяет его актуальный статус `ACTIVE` и роль `CUSTOMER`. `_reserve` проверяет 1–10 разных книг, положительное количество и активные резервы через `get_pending_reservation_usage(42)`. `OrderSettings` допускает по умолчанию до **3 заказов и 75 экземпляров** в активном резерве на покупателя. Здесь два экземпляра укладываются в лимит, и `BookSQLAlchemyREPO.get_list_by_ids_for_update([17])` читает строку книги под `FOR UPDATE NOWAIT`. Если строка уже занята, запрос возвращает конфликт. Если книга недоступна или экземпляров меньше двух, транзакция откатывается.

   Сценарий вызывает `calculate_catalog_line_price(base_price=Decimal("20.00"), discount_percent=10, quantity=2)`. Цена единицы округляется до двух знаков по `ROUND_HALF_UP`, выходит `18.00`, итог — **`36.00 USD`**. `BuyBooks` уменьшает `book.quantity` с `5` до `3`. В той же транзакции сохраняются `OrderModel`, `OrderItemModel` и `PaymentModel` (ORM-модели заказа, позиции и платежа). Заказ и платёж получают статус `pending`, а позиция хранит цену покупки `18.00`.

   После `flush` у записей есть `order_id=501` и `payment_id=901`. В `PaymentModel.stripe_checkout_request` (поле PostgreSQL JSONB) сохраняется запрос для Stripe. Он включает `mode="payment"`, `payment_method_types=["card"]`, `line_items` с `quantity=2`, `currency="usd"`, `unit_amount=1800`, названия книги, URL возврата с `order_id=501` и `metadata` с `order_id="501"`, `payment_id="901"` и сгенерированным `checkout_attempt_id` (строка UUID). Срок `expires_at` считается от времени резерва. `StripeSettings.checkout_ttl_minutes` по умолчанию равен 30, а `checkout_request_ttl_minutes` даёт для него **35 минут**, чтобы оставить запас до минимального окна создания Stripe. После коммита резерв уже есть в базе.

3. **Сервер создаёт сессию Stripe и возвращает ссылку.** `BuyBooks` вызывает `CreateOrderCheckout.create(order_id=501)`. Сценарий под блокировкой проверяет платёж и отмечает начало запроса. После выхода из транзакции `StripeCheckoutGateway.create(payment_id=901, request=…)` вызывает `client.v1.checkout.sessions.create_async`, используя отдельный ключ `bookshop_checkout_<checkout_attempt_id>`. Повтор в Stripe использует сохранённый запрос и тот же ключ.

   Stripe отвечает объектом сессии, который преобразуется в `StripeCheckout` (dataclass). Пусть `session_id="cs_test_checkout_501"`, `status="open"`, `payment_status="unpaid"`. `CreateOrderCheckout._finish` в новой транзакции сверяет идентификаторы, попытку, валюту и сумму, затем сохраняет `session_id` в `PaymentModel.transaction_id` и записывает ссылку. В ответе **`201`** `CheckoutResponse` (JSON-объект) содержит `order_id=501`, `payment_id=901`, `order_status="pending"`, `payment_status="pending"` и `checkout_url`. Браузер открывает Stripe, где покупатель платит `36.00 USD`.

   | Исход создания сессии | Что увидит покупатель |
   | --- | --- |
   | Сессия открыта и URL сохранён | Переход на форму Stripe Checkout. |
   | Ответ потерян или его не удалось сохранить | Заказ остаётся в `pending` с резервом. При `checkout_url=null` браузер открывает `/orders/501`. При доступной повторной попытке `POST /api/orders/501/checkout` вызывает `CustomerOrderCheckout.retry(501, 42)` и повторно создаёт или восстанавливает сессию для этого заказа. |
   | Stripe окончательно отклонил первый запрос или окно первой отправки закрылось до вызова Stripe | Когда отказ можно безопасно подтвердить, `cancel_checkout_reservation` возвращает экземпляры в каталог и ставит `canceled`/`failed`. |

4. **Webhook подтверждает оплату и ставит фоновые задачи.** Stripe отправляет `POST /api/orders/webhook`. `stripe_webhook_router` передаёт необработанное тело запроса, `Stripe-Signature` и `settings.stripe.webhook_secret` в `stripe.Webhook.construct_event`. `StripeCheckoutWebhook.from_payload` извлекает `event_id`, `event_type` и объект Checkout из подписанного события (словаря Python). В примере `event_type="checkout.session.completed"`, `status="complete"`, `payment_status="paid"`, `amount_total=3600`, `currency="usd"` и `payment_intent="pi_test_901"`.

   `ReconcileOrderCheckout.process_webhook(webhook)` начинает транзакцию. `OrderSQLAlchemyRepository.claim_stripe_event(event_id, event_type, session_id)` вставляет квитанцию `StripeWebhookEventModel` (ORM-модель журнала) с уникальным `event_id`. Повтор того же события не меняет заказ. `get_by_id_with_items(501, for_update=True, load_books=False)` блокирует заказ и загружает позиции с платежом. `checkout_mismatch_reason` сверяет `501`, `901`, UUID попытки, Stripe Session, `mode="payment"`, валюту `USD` и сумму в центах `3600`. `get_stripe_binding_conflict` проверяет, свободны ли Stripe Session и Payment Intent от привязки к другому платежу. При несовпадении обработчик сохраняет причину в журнале без подтверждения платежа.

   | Событие Stripe | Переход после проверки данных |
   | --- | --- |
   | `checkout.session.completed` | `complete` и `paid` подтверждают оплату. `complete` и `unpaid` оставляют заказ в ожидании и убирают ссылку. Для нулевой суммы `complete` и `no_payment_required` также считаются подтверждением. |
   | `checkout.session.async_payment_succeeded` | Подтверждает асинхронно завершившийся платёж при успешном состоянии сессии. |
   | `checkout.session.async_payment_failed` | Для `complete` и `unpaid` возвращает резерв, сохраняет `canceled`/`failed`. |
   | `checkout.session.expired` | Для `expired` и `unpaid` возвращает резерв, сохраняет `canceled`/`failed` и помечает сессию истёкшей. |

   В примере `_confirm` сохраняет `payment.status=success`, `payment_intent_id="pi_test_901"`, `paid_at` из события и `order.status=paid`. Остаток уже уменьшен при резерве и остаётся `3`. Если успех пришёл для ранее отменённого заказа, `_confirm` пытается повторно забрать экземпляры под блокировкой. Если их уже недостаточно, ставит `refund_required` при успешном платеже. При подтверждении заказа без этого конфликта `PaymentJobSQLAlchemyRepository.enqueue(order_id=501, clear_cart=False)` в той же транзакции сохраняет запись для рекомендаций. Webhook отвечает `{"status":"ok"}` после обработки. При ошибке БД он отдаёт `503`, а транзакция с квитанцией позволяет Stripe повторить доставку.

5. **Покупатель видит статус, а воркеры завершают обработку.** Оба URL возврата Stripe рендерят тот же шаблон, что `/orders/501`. Его `checkStatus()` запрашивает `GET /api/orders/501/status`. `CustomerOrderCheckout.get(order_id=501, user_id=42)` читает заказ через `OrderSQLAlchemyRepository.get_by_id_for_customer` с фильтром по владельцу. При подтверждённом платеже возвращает `OrderCheckoutStatusDTO` (dataclass, сериализуется в JSON) с `status="paid"`, и страница показывает **«Заказ №501. Заказ оплачен.»** Если Stripe webhook ещё не обработан, покупатель видит ожидание и кнопку «Проверить ещё раз».

   | Фоновая работа | Что меняется после ответа |
   | --- | --- |
   | `retry_pending_order_checkouts`, каждую минуту | Находит незавершённые попытки создать сессию и снова вызывает `CreateOrderCheckout.create(order_id)`. |
   | `cancel_expired_pending_orders`, каждые 10 минут | Забирает записи на сверку из PostgreSQL с временным правом обработки. Использует сохранённый `session_id` или ищет сессию Stripe по времени и `metadata`, затем вызывает `StripeCheckoutGateway.retrieve(session_id)` и `ReconcileOrderCheckout.apply(checkout, claim_token=…)`. Платёж подтверждается или резерв освобождается по проверенному состоянию Stripe. Неопределённый ответ откладывает следующую проверку. |
   | `process_order_payment_jobs`, каждую минуту | `ProcessPaymentJobs.claim` забирает `PaymentJobModel` (ORM-модель задания) из PostgreSQL. `prepare` через `CustomerEventSQLAlchemyREPO` записывает одно событие `PURCHASE` для строки книги `17` и отмечает `events_saved`. `CustomerPersonalBooksRecoProfile.rebuild_after_purchase(42)` перечитывает события из PostgreSQL, пересчитывает профиль, сохраняет вектор в Qdrant (векторная БД), если у книг есть векторы, и обновляет кэш Redis (хранилище ключей). Успешная обработка удаляет задание. При повторе `events_saved` исключает повторную запись покупки. |
   | Очистка после оплаты заказа из `POST /api/orders/from-cart` | Дополнительное задание `CART` передаёт снимок позиций в `CartSQLAlchemyRepository.remove_unchanged_items`. Удаляются строки той же корзины, у которых совпадают ID, версия, книга и количество. В примере `/cart` вызвал `POST /api/orders` без снимка строк, поэтому **два купленных экземпляра по-прежнему видны в корзине**. |

   Stripe-события о возвратах и спорах проходят через `process_post_payment` в `StripePaymentReviewModel` (ORM-модель очереди для разбора). Оператор подтверждает разбор в SQLAdmin. Автоматическое изменение заказа и остатков на основании этих событий не предусмотрено. Отгрузку и доставку оператор отмечает отдельными действиями.
