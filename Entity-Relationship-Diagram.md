# TrackPulse - Entity Relationship Diagram (ERD)

The TrackPulse database uses a relational MySQL schema designed to ensure strict transactional consistency and clear status auditing for last-mile retail deliveries.

---

## Entity Relationship Diagram

```text
+---------------------------------+          +---------------------------------------------------+
|              users              |          |                    deliveries                     |
+---------------------------------+          +---------------------------------------------------+
| id (PK)         : INT           |<----+    | id (PK)                 : INT                     |
| full_name       : VARCHAR(255)  |     |    | retailer_id (FK)        : INT                     |
| phone_number    : VARCHAR(50)   |     +---| dispatcher_id (FK)      : INT (NULLABLE)          |
| role            : ENUM          |     +---| rider_id (FK)           : INT (NULLABLE)          |
| created_at      : TIMESTAMP     |     |    | customer_name           : VARCHAR(255)            |
+---------------------------------+     |    | customer_phone          : VARCHAR(50)             |
                                        |    | delivery_address        : TEXT                    |
                                        |    | item_description        : TEXT                    |
                                        |    | qr_verification_code    : VARCHAR(20)             |
                                        |    | status                  : ENUM                    |
                                        |    | created_at              : TIMESTAMP               |
                                        +---------------------------------------------------+
                                                              |                         
                                                              | 1                       
                                                              |                         
                                                              | N                       
                                        +---------------------------------------------------+
                                        |               delivery_status_logs                |
                                        +---------------------------------------------------+
                                        | id (PK)                 : INT                     |
                                        +---| delivery_id (FK)        : INT                     |
                                             | previous_status         : VARCHAR(50) (NULLABLE)  |
                                             | new_status              : VARCHAR(50)             |
                                             | changed_by_user_id (FK) : INT (NULLABLE)          |
                                             | timestamp               : TIMESTAMP               |
                                             +---------------------------------------------------+