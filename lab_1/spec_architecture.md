# Component Architecture

## Components

| Component | Responsibility |
| --- | --- |
| Pika-8 Web | Login, catalog, purchase, publishing, review, library, and refund UI. |
| API Gateway / Backend | Route requests and enforce authentication. |
| Game Service | Create and query `Game` and `Developer` records. |
| Library Service | Query and update `LibraryRecord` and `Transaction`. |
| Review Service | Create reviews and calculate average ratings. |
| Refund API | Validate refunds, coordinate PaymentProcessing, and return outcomes. |
| Data Access | Persistent read/write operations for domain services. |
| Pika-8 Database | Store Pika-8 Hub entities. |

## Interfaces

| Interface | Provided by | Used by |
| --- | --- | --- |
| `I_WebApp` | Pika-8 Web | Player / Developer |
| `I_ApplicationAPI` | API Gateway / Backend | Pika-8 Web |
| `I_GameCatalog` | Game Service | API Gateway |
| `I_LibraryManagement` | Library Service | API Gateway / Refund API |
| `I_ReviewManagement` | Review Service | API Gateway |
| `I_Refund` | Refund API | API Gateway |
| `I_AuthValidation` | Auth Service | API Gateway / Refund API |
| `I_PaymentOperations` | PaymentProcessing | Purchase/refund flows |
| `I_DataPersistence` | Data Access | Domain services |
| `I_Database` | Pika-8 Database | Data Access |
| `I_Notification`, `I_ExternalAPI` | Future adapters | Pika-8 Hub; not implemented |

## Dependencies

- Pika-8 Web requires `I_ApplicationAPI`.
- API Gateway requires domain service, refund, and auth interfaces.
- Refund API requires auth, library, and payment interfaces.
- Domain services require `I_DataPersistence`.
- Data Access requires `I_Database`.

## Constraints

- The refund limit is purchase age at most 31 days and playtime below 120 minutes. A playtime of 120 minutes or more is rejected.
- Protected operations require token validation.
- Pika-8 Hub must not store passwords, raw card numbers, or CVV values.
- SMS/Email and a generic External API have no current requirement and are only future seams.

## System boundary

Pika-8 Hub is the enclosing system boundary. Pika-8 Web is the UI component inside that boundary and is the actor-facing application used by Player and Developer.
