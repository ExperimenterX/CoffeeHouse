# CoffeeHouse | Relational Database and Full-Stack Management System

CoffeeHouse is a full-stack coffee shop management application originally developed as a database systems coursework project at the University of Illinois Chicago. It simulates the operations of an independent coffee shop, emphasizing relational database design, SQL, inventory management, transactional workflows, and business reporting.

The project was subsequently extended with authenticated staff workflows, order lifecycle management, database-side reporting, query optimization, and a database-grounded AI assistant.

## Project links

| Resource | Link |
| --- | --- |
| Frontend source | [CoffeHouse-WebApp (React)](https://github.com/ExperimenterX/CoffeHouse-WebApp/tree/develop) |
| Backend source | [CoffeHouse-web (Python / FastAPI)](https://github.com/ExperimenterX/CoffeHouse-web/tree/develop) |
| Frontend preview | [CoffeeHouse on Vercel](https://coffe-house-web-app.vercel.app/) |

The frontend preview is hosted separately and does not have a currently hosted backend associated with this case study. The source repositories contain the updated implementation and are published independently. This showcase provides a consolidated engineering overview of both components.

## Engineering highlights

| Highlight | Result |
| --- | --- |
| Relational database | 14+ connected tables covering shop operations |
| Backend APIs | 15+ REST endpoints across customer, staff, inventory and reporting workflows |
| Integration testing | 35 passing integration tests against PostgreSQL 17 |
| Database performance evaluation | 200,000 synthetic orders and 5,000 extra menu items |
| Barista queue query | 69.11 ms to 0.08 ms with indexing |
| Monthly reporting query | 442.61 ms to 145.34 ms with indexing |

Performance results are specific to the controlled query-level benchmarks on synthetic data. They are not production traffic metrics or end-to-end page-load measurements.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, React Router, JavaScript, Vite |
| Backend | Python, FastAPI, SQLAlchemy 2, Pydantic |
| Database | PostgreSQL 17, relational modeling, SQL functions, triggers, partial indexes |
| Authentication | bcrypt, signed JWTs, role-based access control |
| AI integration | OpenAI API, structured database context retrieval |
| Hosting | Vercel frontend preview; Railway Procfile configuration for the backend |
| Testing | PostgreSQL integration tests, browser workflow verification |

## System architecture

The frontend and backend are maintained as separate source repositories while sharing a common application domain. FastAPI exposes the business workflows, SQLAlchemy provides application-level access to PostgreSQL, and database-side SQL functions support aggregated reporting.

```mermaid
flowchart LR
    C["Customer"] --> UI["React interface"]
    B["Barista"] --> UI
    M["Manager"] --> UI
    UI <-->|"REST APIs"| API["FastAPI backend"]
    API --> AUTH["Authentication and role checks"]
    AUTH --> S["Order, inventory and staff services"]
    S --> ORM["SQLAlchemy data access"]
    ORM <--> DB[("PostgreSQL")]
    DB --- REPORT["SQL reporting functions"]
    API --> AI["Database-grounded AI assistant"]
    AI --> ORM
    AI <-->|"Generation request"| LLM["OpenAI API"]
```

This is a conceptual system view rather than a physical deployment diagram. The linked source repositories provide the detailed implementation.

## Application workflows

### Customer

- Browse menu items and dietary attributes.
- Select products and quantities.
- Apply applicable promotions and discounts.
- Submit orders with simulated payment.
- Track or cancel an eligible order and ask natural-language questions about menu products.

### Barista

- Sign in using staff credentials.
- Access the active preparation queue.
- Advance orders through preparation and completion.
- Submit restock requests.

### Manager

- Manage employees and account onboarding.
- Assign dated shifts and view assigned working hours (not payroll or attendance).
- Review and fulfill restock requests.
- Monitor inventory and promotions.
- View revenue, gross profit, discounts, and operational reports.

The application is a business simulation, not a real payment processor or a production point-of-sale deployment.

## Relational database design

The database is the central engineering focus of CoffeeHouse. The model represents connected business entities instead of storing order details, recipes, or inventory information in isolated, duplicated records.

| Domain | Representative entities and relationships |
| --- | --- |
| Sales | Customers, orders, order items, transactions |
| Menu and recipes | Menu items, recipes, recipe steps, recipe ingredients |
| Inventory | Ingredients, inventory quantities, restock requests |
| Promotions | Promotions and applied discount information |
| Employee management | Employees, manager relationships, staff accounts |
| Scheduling | Dated shift assignments and assigned working hours |

### Entity-relationship model

The following relationship diagram is adapted from the updated parent repository documentation. It uses actual domain entity names and cardinalities, without reproducing field-by-field definitions.

```mermaid
erDiagram
    EMPLOYEE ||--o{ EMPLOYEE : manages
    EMPLOYEE ||--o| MANAGER : "is a"
    EMPLOYEE ||--o| BARISTA : "is a"
    EMPLOYEE ||--o| ACCOUNT : "signs in with"
    BARISTA ||--o{ SHIFT_SCHEDULE : assigned
    CUSTOMER ||--o{ ORDERS : places
    BARISTA |o--o{ ORDERS : prepares
    ORDERS ||--|{ CUSTOMER_ORDERS : contains
    MENUITEM ||--o{ CUSTOMER_ORDERS : "sold as"
    PROMOTION |o--o{ CUSTOMER_ORDERS : discounts
    PROMOTION ||--o{ PROMOTED_MENU_ITEMS : covers
    MENUITEM ||--o{ PROMOTED_MENU_ITEMS : "promoted by"
    MENUITEM ||--o| RECIPE : "made by"
    RECIPE ||--o{ RECIPE_STEPS : has
    RECIPE ||--o{ RECIPE_INGREDIENTS : uses
    INVENTORY ||--o{ RECIPE_INGREDIENTS : "used in"
    INVENTORY ||--o{ RESTOCK_REQUEST : "requested in"
    EMPLOYEE ||--o{ RESTOCK_REQUEST : requests
    MANAGER |o--o{ RESTOCK_REQUEST : reviews
    REFILL |o--o| RESTOCK_REQUEST : fulfills
    MANAGER ||--o{ REFILL : places
    REFILL ||--|{ RESTOCKS : contains
    INVENTORY ||--o{ RESTOCKS : restocked
    TRANSACTIONS ||--o| ORDER_UPDATE : records
    ORDERS ||--o{ ORDER_UPDATE : "paid or refunded"
    TRANSACTIONS ||--o| REFIL_UPDATE : records
    REFILL ||--o| REFIL_UPDATE : paid
```

### Design considerations

- Employees have a self-referencing manager relationship, with a database trigger enforcing the manager subtype and API validation against reporting cycles.
- Historical order lines preserve price, ingredient cost and discount at the time of sale.
- Dated shift schedules preserve historical assignments when future shifts change.
- Database constraints prevent negative inventory quantities and unsupported order statuses.
- Migrations preserve legacy tables and existing records rather than replacing the original schema.

The backend repository contains the migrations and SQL implementation. The original course ER image is maintained in the parent project; the diagram above reflects the updated schema relationships.

## Order lifecycle and inventory management

CoffeeHouse models the relationship between ordering, simulated payment, preparation, and fulfillment.

```mermaid
stateDiagram-v2
    [*] --> pending_payment: order created
    pending_payment --> paid: payment (stock deducted, ledger entry)
    pending_payment --> cancelled
    paid --> preparing: barista starts
    paid --> cancelled: refund and restock
    preparing --> completed
    preparing --> cancelled: refund only
    completed --> [*]
    cancelled --> [*]
```

The backend calculates ingredient usage from the quantity of purchased menu items and their defined recipes. Inventory changes reflect the required ingredient quantities rather than simply subtracting a fixed amount of each menu product.

### Transaction consistency and concurrency

Payment executes in a single database transaction. The backend locks the order and required stock rows in a consistent order, validates availability, deducts ingredient quantities, records the cost, and appends a ledger entry. A failure rolls the transaction back. Row-level locking prevents simultaneous purchases from overselling stock.

Payments, refunds, and inventory refills append signed ledger entries with running balances. An advisory lock serializes ledger writes. Restock requests are approved and fulfilled by a manager, and fulfillment updates stock through the refill workflow.

Promotion eligibility is evaluated by active time window, product association, and applicable discount. Discounts do not stack; the largest eligible discount is captured for the order's 30-minute payment window.

## PostgreSQL reporting and SQL

The original project was designed to explore SQL and relational modeling. The updated implementation extends this focus by moving key business reporting calculations into PostgreSQL functions.

The manager dashboard uses the following PostgreSQL reporting functions:

| SQL function | Purpose |
| --- | --- |
| `report_current_month()` | Current-month revenue, discounts, ingredient cost, gross profit, restock spend and order/item counts |
| `report_sales_summary(start, end)` | Date-range sales and cost aggregates |
| `report_item_sales(start, end)` | Units sold, net sales, discounts, cost and item share |
| `report_discounts(start, end)` | Promotion usage and total discounts |
| `report_assigned_hours(start, end)` | Assigned shifts and hours per barista |

Example queries:

```sql
SELECT * FROM report_current_month();
SELECT * FROM report_item_sales('2026-01-01', '2026-01-31');
```

Revenue is calculated from the order and refund ledger entries. Gross profit is revenue minus captured ingredient cost; wages, rent, and other operating expenses are outside this simulation. Restock spending is reported separately.

Database functions provide a reusable interface to aggregation and reporting logic, while the backend exposes those results to the management interface through REST APIs.

This approach keeps calculations close to their underlying relational data and makes report logic easier to reuse and validate. Accurate gross-profit reporting depends on meaningful ingredient and product cost data, not just order totals.

The actual SQL definitions and migration history are maintained in the [backend repository](https://github.com/ExperimenterX/CoffeHouse-web/tree/develop).

## Database indexing and performance

Frequently accessed workflows, such as the active barista queue and monthly reporting, benefit from indexes that match the application's query patterns.

The updated application was benchmarked with 200,000 synthetic orders and 5,000 extra menu items on PostgreSQL 17.2. The results are median `EXPLAIN ANALYZE` execution times over seven runs on one development machine.

| Query | Without indexes (ms) | With indexes (ms) |
| --- | ---: | ---: |
| Barista queue | 69.11 | 0.08 |
| Orders paid in last 7 days | 84.51 | 0.69 |
| Current-month report | 442.61 | 145.34 |
| Ledger, last 7 days | 78.52 | 0.52 |
| Sales of one item | 92.13 | 0.12 |
| Ledger entry for an order | 20.65 | 0.04 |
| Gluten-free menu | 0.96 | 0.31 |

The two workloads illustrate different database optimization characteristics. Selective queue queries can benefit substantially from indexed access, while aggregation-heavy reporting still requires processing relevant rows even after indexing improves the access path.

The project also includes dietary attribute filtering and removes an artificial frontend loading delay from the earlier implementation. No end-to-end menu-loading improvement is claimed from the query-level measurements.

## Authentication and staff access control

The updated implementation introduces staff authentication, one-time temporary account credentials, backend-enforced role checks, and separate barista and manager workflows. Temporary passwords are hashed with bcrypt and changed at first sign-in. Signed JWTs use an eight-hour default expiration, and account state and role are checked against the database on requests. Password changes, resets, and deactivation revoke existing tokens. Customers track their own orders using unguessable tokens.

The server validates access to staff-only operations rather than relying on hidden UI controls as its authorization mechanism. Employees are assigned shifts through dated scheduling records, allowing managers to calculate assigned hours from structured data.

## Database-grounded AI assistant

The application includes a natural-language assistant for questions about menu items, ingredients, dietary attributes, promotions and popular products.

The `POST /assistant/ask` endpoint retrieves menu records, ingredients, dietary flags, active promotions and the five most-ordered items from PostgreSQL and uses them as context for the OpenAI request. The queries exclude customer, employee, cost, stock-level and ledger data. This is a structured retrieval approach over relational data rather than an embedding-based vector search pipeline.

OpenAI credentials are configured server-side, and the frontend communicates with the application's backend instead of directly exposing the provider integration.

The assistant's backend integration was tested with a substituted model. A live OpenAI request requires local credentials and has not been independently verified in the reported testing.

## Development and verification

CoffeeHouse originated as a database-focused academic team project and was implemented around a working simulation of shop operations. The December 2026 portfolio enhancement extended the earlier application with staff authentication, promotions, enhanced order and inventory workflows, reporting functions, migration support, and query optimization.

The reported verification for the updated implementation includes:

- 35 passing integration tests against PostgreSQL 17.
- Browser verification of customer, barista, and manager workflows.
- Successful frontend lint and production build.
- Migration validation using the original schema and sample data.
- Query-level benchmarks over 200,000 synthetic orders.

The project does not claim a live production customer base. The current implementation has been tested locally, and live OpenAI calls, an upgrade against an existing personal database, and a new Railway deployment have not been verified in this development cycle.

## Source code and local setup

The parent project documentation specifies Python 3.10+, Node.js 20+, and PostgreSQL. The implementation was tested with Python 3.12, Node 20, and PostgreSQL 17.

For a fresh local setup:

1. Configure PostgreSQL and the backend with `DATABASE_URL` and a server-side `JWT_SECRET`.
2. Install Python dependencies and use the migration runner to initialize a fresh database. The parent project contains the original baseline schema and migration-related documentation.
3. Create a manager account with the provided CLI, then start the FastAPI application on port 8888.
4. Install the frontend dependencies, configure `VITE_BACKEND_URL`, and run the Vite development server on port 5173.
5. Optionally configure `OPENAI_API_KEY` on the backend to enable live assistant responses.

Use a disposable database for integration tests, and test upgrades on a copy of any existing database.

The frontend and backend should be run together from compatible revisions because the API contracts changed during the portfolio enhancement. Local execution requires PostgreSQL and appropriate server-side authentication configuration. OpenAI credentials are only needed for live assistant responses.

- [Backend source and database implementation](https://github.com/ExperimenterX/CoffeHouse-web/tree/develop)
- [Frontend source and UI implementation](https://github.com/ExperimenterX/CoffeHouse-WebApp/tree/develop)
- [Hosted frontend preview](https://coffe-house-web-app.vercel.app/)
