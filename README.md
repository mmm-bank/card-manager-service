# card-manager-service

Сервис управления банковскими картами: выпуск карт и счетов, привязка дополнительных карт, просмотр списка карт пользователя.

## Стек

Go, `chi/v5`, PostgreSQL (`pgx/v5`), `zap`, `validator/v10`, `mmm-bank/infra` (`middleware`, `security`).

## Как работает

- Генерирует 16-значный номер карты с контрольной цифрой по **алгоритму Луна** (`777777...`) и 20-значный номер счёта.
- Шифрует `card_number` и `phone_number` через AES (`infra/security`) перед сохранением в PostgreSQL.
- Синхронно создаёт счёт и привязывает карту в `transaction-service` по HTTP (`/service/account/...`).

## Эндпоинты (`:8080`)

Все ручки ожидают `Authorization: Bearer <jwt>` (идентификатор `user_id` извлекается middleware):

- `POST /cards/create` — выпуск карты и создание нового счёта в `transaction-service`.
- `POST /cards/create/link` — выпуск карты и привязка к счёту в `transaction-service`.
- `GET /cards/all` — получение списка карт пользователя с расшифровкой номеров карт и телефонов.

## Переменные окружения

| Переменная | Описание |
|---|---|
| `POSTGRES_URL` | Строка подключения к PostgreSQL (`card_db`) |
| `AES_KEY` | Ключ AES-шифрования номеров карт и телефонов |
| `TRANSACTION_SERVICE_URL` | Базовый URL `transaction-service` (например `http://transaction-service:8080`) |
