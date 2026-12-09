# Specification of ER-model for Pika-8 Hub

## **Goal**

Describe the data structure to save *user* and *developer* profiles, *games*, *reviews*.

## **Entities & Attributes**

- **`User`:** `id` (UUID, PK), `username` (String), `email` (String), `registration_date` (DateTime)

- **`Developer`:** `id` (UUID, PK), `user_id` (UUID, FK), `company` (String), `company_contact` (String)

- **`Game`:** `id` (UUID), `developer_id` (UUID, FK), `tittle` (String), `description` (TEXT), `base_price` (DECIMAL), `discount` (Integer), `release_date` (DateTime)

- **`Review`:** `id` (UUID), `user_id` (UUID, FK), `game_id` (UUID, FK), `rating` (Integer), `comment` (TEXT), `creation_time` (DateTime)

- **`LibraryRecord` (Junction):** `user_id` (UUID, FK), `game_id` (UUID, FK), `playtime` (Interval)

- **`Transaction`:** `id` (UUID, PK), `user_id` (UUID, FK), `game_id` (UUID, FK), `amount` (DECIMAL), `purchase_date` (DateTime), `status` (String)

## **Relationships**

- `User` can be or not be a `Developer` ( 1:(0..1) )
- `Developer` can have zero or many `Games` ( (1..N):N )
- `User` has many `LibraryRecords` and `Transactions` ( 1:N )
- `Game` is associated with many `LibraryRecords` and `Transactions` ( 1:N )
- `User` writes a `Review` ( 1:N )
- `Game` gets a `Review` ( 1:N )

## **Actors**

1. **`Player`** - User, that checks out games, buys them, saves them in library, leaves and reads rewies.
2. **`Developer`** - Specialised user, that can publish games, control his publishes(inherits basic **`Player`** capabilities).

## **System Components**

- **Pika-8 Web** is the browser UI for players and developers. Pika-8 Hub is the system boundary containing Pika-8 Web and all backend components.
- **API Gateway / Backend** receives requests and routes them to the application services.
- **Game Service** handles game publication and catalog operations (`Game`, `Developer`).
- **Library Service** handles ownership and transaction state (`LibraryRecord`, `Transaction`).
- **Review Service** handles reviews and average ratings (`Review`).
- **Refund API** validates refund requests, coordinates payment, and updates library and transaction state.
- **Data Access** provides persistence operations for the application services.
- **Pika-8 Database** stores all Pika-8 Hub entities.

## **Interfaces**

- `I_WebApp`, `I_ApplicationAPI`, `I_GameCatalog`, `I_LibraryManagement`, `I_ReviewManagement`, `I_Refund`, `I_DataPersistence`, and `I_Database` are internal contracts.
- `I_AuthValidation` is provided by Auth Service and is required for protected actions.
- `I_PaymentOperations` is provided by PaymentProcessing for purchases and refunds.
- `I_Notification` and `I_ExternalAPI` are future optional contracts only.

## **Main Goals**

- Enable developers to publish games
- Allow players to purchase games
- Create a review system

## **Acceptance Criteria**

1. **PK Type:** Thou shalt make all Primary Keys as `UUID`.

2. **Normalization:** Thy model shalt be Third Normal Form (3NF).

3. **Relationship Attributes:** Where Many-to-Many relationships require state (e.g., `playtime` per user, `purchase_date`), thou shalt utilize junction tables (`LibraryRecord`, `Transaction`).

4. **Naming Consistency:** Thou shalt not name thy field and entities differ betwixt thy specification and thy Mermaid diagram, but shalt they match character for character. Thou shalt keep to thine casing uniform and unto thine attribute, thou shalt decree only in `snake_case`.

5. **Declarative Syntax:** Thou shalt scribe thy diagram in Mermaid tongue. Thou shalt bear true to witness to thy cardinalities and thou shalt etch every Foreign Key reference upon thy path.

6. **NFRs:** The specification must include quantifiable Non-Functional Requirements
