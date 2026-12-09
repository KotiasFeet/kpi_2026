# Specification of UC-006: Request Game Refund

## Roles and responsibilties

- **Player** — sends requests and recieves success/error.
- **Pika-8 Hub** — accepts user request, sends it to Refund API and shows final result.
- **Refund API** — checks authentication, policy, payment status, access.
- **Auth Service** — checks token і returns result.
- **LibraryService** — returns transaction data/status and updates library access / transaction status.
- **PaymentProcessing** — accepts refund і reurns status.

## Початок, кроки й потоки

1. **Start:** Player presses Refund for an owned game and sends `requestRefund(gameId)` to Pika-8 Hub.
2. Pika-8 Hub sends `submitRefundRequest(userId, gameId, token)` to Refund API.
3. Refund API sends `validateUser(token)` to Auth Service.
4. Auth Service returns `userValidated()` or auth failure. In case of failure Pika-8 Hub shows Player rejected request and precces is ended.
5. Valid request asks for `getTransactionAndLibrary(userId, gameId)` in LibraryService.
6. LibraryService rturns `transactionId`, `purchaseDate`, `playTime`, `amount`.
7. Refund API checks polices in order of:
   - `ageDays > 31` -> returns `Time limit exceeded`;
   - `playTime >= 120` -> returns `Playtime limit exceeded`;
   - request to payment processing.

## Повідомлення й асинхронне продовження

- `requestRefund(gameId)` — Player to Pika-8 Hub; Hub accepts the request and procceeds to Refund API.
- `submitRefundRequest(...)` — Pika-8 Hub to Refund API; API must rely or send authentication/action rejection.
- `validateUser(token)` — Refund API to Auth Service; expects `userValidated()` or failure.
- `getTransactionAndLibrary(...)` — Refund API to LibraryService; expects purchase/library data.
- `checkRefundStatus(transactionId)` — Refund API to PaymentProcessing; statuc `PENDING` - polling up to 3 checks, after that proccess continues to initiation or timeout.
- `initiateRefund(transactionId, amount)` — Refund API to PaymentProcessing; `SUCCESS` starts local changes, `FAILURE` runs up to 4 times, timeout leads to a saparate  reconciliation outcome.
- `revokeGameAccess(...)` and `updateTransactionStatus(..., "REFUNDED")` — local changes in LibraryService after accepted payment success.
- As a result, Refund API sends Pika-8 Hub  `200 OK`, `403` or timeout/reconciliation; Pika-8 Hub sends corresponding action to Player.

## Розгалуження та паралельність

- **IF/ELSE:** check for payments age and playtime runs before the request to payment
- **Fork:** after `refundAccepted(status="SUCCESS")` runs local independent LibraryService changes: revoke access and update transaction status.
- **Join:** success response only after recieving both `accessRevoked()` and `statusUpdated()`.

Not additianal paralel proccesing, exept for fork/join, so as not to contradict the sequential messages in sequence diagrams GC-004–GC-006.

## Границі й outcome

- Valid request: `purchase age <= 31 days` and `playTime < 120 minutes`.
- Time rejection: `purchase age > 31 days`, regardless of playtime.
- Playtime rejection: `playTime >= 120 minutes` for a purchase younger than 31 days.
- Auth rejection: invalid/unavailable Auth Service.
- Payment timeout/reconciliation: external payment does not returns success within retry policy.
- All outcomes have evident terminal event for Pika-8 Hub and Player.

## Traceability до UC, REQ і Sequence

| Artefact | Coordinated part of the proccess |
| --- | --- |
| REQ-006 / GS-004 | `<=31` days, `<120` mins -> revoke access & initiate refund |
| REQ-007 / GS-005 | `>31` days -> `403 Time limit exceeded` |
| REQ-008 / GS-006 | `>=120` mins -> `403 Playtime limit exceeded` |
| GC-004 | validate user, read library, poll PENDING, initiate refund, revoke access, update status, success |
| GC-005 | time-limit rejection after auth and library lookup |
| GC-006 | playtime-limit rejection after auth and library lookup |
