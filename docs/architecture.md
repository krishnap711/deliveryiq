# DeliveryIQ System Architecture

## 1. Architecture Overview

DeliveryIQ follows a layered architecture that separates
application operations, transactional storage, data
ingestion, analytical processing, and business intelligence.

The architecture is designed to demonstrate the complete
data lifecycle from business activity to analytical insight.

## 2. High-Level Architecture

```mermaid
flowchart TD
    U[Application Users]
    UI[Streamlit Interface]
    API[FastAPI Backend]
    AUTH[Authentication and Authorization]
    SIM[Python Data Simulator]
    OLTP[(PostgreSQL Operational Database)]
    ING[Python Data Ingestion]
    STG[(Warehouse Staging)]
    DBT[dbt Transformations]
    DW[(Dimensional Data Warehouse)]
    BI[Tableau Dashboards]
    AF[Apache Airflow]

    U --> UI
    UI --> API
    API --> AUTH
    AUTH --> OLTP
    SIM --> API
    OLTP --> ING
    ING --> STG
    STG --> DBT
    DBT --> DW
    DW --> BI
    AF -. Orchestrates .-> ING
    AF -. Orchestrates .-> DBT
```

The simulator may use shared application services for
efficient bulk generation while preserving business rules.

## 3. Application Interface

### Technology

- Swagger UI
- Streamlit

### Purpose

Provide a minimal interface for interacting with
the application.

### Responsibilities

- User registration.
- User login.
- Restaurant registration.
- Driver registration.
- Menu browsing.
- Order placement.
- Delivery updates.
- Customer support.
- Manager administration.

### Design Decision

Swagger UI will initially be used to develop and test
API endpoints.

Streamlit will later provide a minimal interactive
application interface.

Advanced frontend development is not the primary
objective of this project.

## 4. Backend Application

### Technology

- Python
- FastAPI
- Pydantic
- Psycopg

### Purpose

Implement application logic and provide controlled
access to the operational database.

### Responsibilities

- Receive API requests.
- Validate incoming information.
- Authenticate users.
- Authorize application operations.
- Apply business rules.
- Execute database transactions.
- Handle application errors.
- Return structured API responses.
- Record relevant application events.

### Design Decision

FastAPI provides a lightweight framework for developing
REST APIs with automatic API documentation.

Pydantic provides structured request and response
validation.

Psycopg provides PostgreSQL connectivity and allows
explicit SQL and transaction management.

## 5. Authentication and Authorization

### Authentication

The application will authenticate users using their
registered credentials.

Passwords will be securely hashed using an appropriate
password-hashing algorithm.

Authentication credentials and tokens must be handled
securely.

### Authorization

The application will implement role-based access control.

Authorization decisions will consider:

- User identity.
- Assigned roles.
- Assigned permissions.
- Account status.
- Resource ownership.
- Restaurant membership.
- Delivery assignment.
- Support ticket assignment.

### Initial Manager Bootstrap

A dedicated setup script will securely create the
initial platform manager account.

The script will obtain credentials through secure
configuration or interactive input.

The manager account will be assigned the platform
manager role.

The setup process must avoid accidentally creating
duplicate administrator accounts.

## 6. Operational Database

### Technology

PostgreSQL

### Database Name

deliveryiq

### Workload Type

Online Transaction Processing (OLTP)

### Purpose

Store normalized application data and support
transactional business operations.

### Responsibilities

- Store user accounts and permissions.
- Store restaurant and customer profiles.
- Store orders and order items.
- Store delivery records.
- Store financial transactions.
- Store customer support information.
- Preserve relevant historical events.
- Maintain data integrity.

## 7. Operational Database Schemas

The operational database will initially contain five
logical schemas.

### 7.1 identity

Responsible for authentication and authorization.

Planned tables:

- users
- roles
- user_roles
- permissions
- role_permissions

### 7.2 operational

Responsible for core food delivery operations.

Planned tables:

- customers
- customer_addresses
- restaurants
- restaurant_staff
- drivers
- menu_items
- orders
- order_items
- deliveries
- order_status_history
- reviews

### 7.3 finance

Responsible for financial transactions.

Planned tables:

- payments
- refunds

### 7.4 support

Responsible for customer support operations.

Planned tables:

- support_tickets
- support_ticket_messages
- support_ticket_history

### 7.5 audit

Responsible for administrative and security audit records.

Planned tables:

- audit_logs

The initial design contains 22 proposed tables.

Additional tables may be introduced if required by
registration approvals, delivery assignment history,
security, or other business requirements.

Schemas provide logical organization. Security must be
implemented separately through database permissions
and application authorization.

## 8. Database Design Principles

The operational database will use:

- Primary keys.
- Foreign keys.
- Unique constraints.
- NOT NULL constraints.
- CHECK constraints.
- Appropriate data types.
- Database transactions.
- Normalization.
- Appropriate indexes.
- Historical event records.
- Consistent timestamp conventions.

Monetary values will use exact decimal data types
rather than floating-point types.

Historical transaction values must be preserved
independently of current menu prices and commission rates.

Database design decisions will be documented in the
data dictionary and entity relationship diagrams.

## 9. Database Development

### Technology

DBeaver

### Purpose

Provide a graphical environment for developing,
executing, inspecting, and debugging SQL.

### Responsibilities

- Create schemas.
- Create tables.
- Inspect relationships.
- Execute SQL queries.
- Validate database constraints.
- Inspect application-generated records.
- Develop entity relationship diagrams.
- Investigate database issues.

All database creation and modification scripts must
be saved in the project repository.

DBeaver is a development tool and is not a runtime
dependency of the application.

## 10. Synthetic Data Generation

### Technology

- Python
- Faker

### Purpose

Generate realistic synthetic business activity for
data engineering and analytical workloads.

### Responsibilities

- Generate synthetic user profiles.
- Generate restaurants and menus.
- Generate driver profiles.
- Simulate customer orders.
- Simulate payment outcomes.
- Simulate delivery assignments and completion.
- Simulate customer reviews.
- Simulate support tickets.
- Simulate refund requests.

### Design Principles

- Use configurable data volumes.
- Use reproducible random seeds.
- Preserve referential integrity.
- Follow application business rules.
- Generate realistic temporal patterns.
- Support efficient bulk generation when required.
- Avoid unnecessary storage of generated files.

## 11. Data Ingestion Layer

### Technology

- Python
- SQL
- Psycopg

### Purpose

Transfer operational data into warehouse staging tables.

### Responsibilities

- Perform initial full extraction.
- Perform incremental extraction.
- Maintain extraction checkpoints.
- Extract new and updated records.
- Validate extracted records.
- Load warehouse staging tables.
- Handle duplicate records.
- Record ingestion statistics.
- Record rejected records.
- Support safe pipeline retries.

### Incremental Processing

Incremental ingestion will initially use appropriate
source timestamps and stable identifiers.

The implementation must account for:

- Multiple records with identical timestamps.
- Updated source records.
- Late-arriving records.
- Failed pipeline executions.
- Duplicate extraction during retries.
- Deleted records or deactivation events.

The final checkpoint strategy will be selected during
pipeline implementation.

## 12. Analytical Data Warehouse

### Technology

PostgreSQL

### Database Name

deliveryiq_dw

### Workload Type

Online Analytical Processing (OLAP)

### Purpose

Store analytical datasets optimized for reporting,
aggregation, and business intelligence.

### Design Decision

The operational and analytical databases will initially
run on the same local PostgreSQL server.

Separate databases provide logical separation between
transactional and analytical data.

This does not provide complete physical resource
isolation. Both databases will initially share the
same server resources.

## 13. Warehouse Data Layers

### Staging Layer

Contains ingested source records and standardized
representations of operational data.

Responsibilities:

- Preserve relevant source information.
- Track ingestion metadata.
- Standardize basic data formats.
- Prepare records for transformation.

### Intermediate Layer

Contains reusable business logic and joined datasets.

Responsibilities:

- Combine related source records.
- Apply business definitions.
- Resolve relationships.
- Prepare analytical calculations.

### Data Mart Layer

Contains business-oriented analytical models.

Responsibilities:

- Provide fact tables.
- Provide dimension tables.
- Support reporting and dashboard queries.
- Expose consistent business metrics.

## 14. Dimensional Data Modeling

The warehouse will use dimensional modeling techniques.

### Proposed Dimension Tables

- dim_customer
- dim_restaurant
- dim_driver
- dim_menu_item
- dim_date
- dim_time
- dim_geography
- dim_support_category

### Proposed Fact Tables

- fact_orders
- fact_order_items
- fact_deliveries
- fact_payments
- fact_refunds
- fact_support_tickets
- fact_reviews

The grain of each fact table must be explicitly defined
before implementation.

Historical dimension changes will be handled using
appropriate slowly changing dimension techniques
where justified.

The final warehouse model will be designed after
examining operational data and analytical requirements.

## 15. Data Transformation

### Technology

dbt

### Purpose

Develop modular, version-controlled SQL transformation
models inside the analytical warehouse.

### Responsibilities

- Standardize analytical datasets.
- Implement reusable business logic.
- Manage model dependencies.
- Build fact and dimension tables.
- Implement data quality tests.
- Generate model documentation.
- Maintain data lineage.
- Support incremental analytical models.

### Processing Approach

The project will primarily follow an ELT architecture:

1. Extract operational data.
2. Validate and load data into warehouse staging.
3. Transform loaded data using dbt.

Some validation and technical preprocessing may occur
before loading.

## 16. Workflow Orchestration

### Technology

Apache Airflow

### Purpose

Schedule, coordinate, and monitor data processing
workflows.

### Proposed Workflow

```mermaid
flowchart TD
    A[Start Pipeline]
    B[Extract Source Data]
    C[Validate Records]
    D[Load Warehouse Staging]
    E[Run dbt Models]
    F[Run Data Quality Tests]
    G[Record Pipeline Results]
    H[Complete Pipeline]
    I[Handle Failure]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H

    B -. Failure .-> I
    C -. Failure .-> I
    D -. Failure .-> I
    E -. Failure .-> I
    F -. Failure .-> I
```

### Responsibilities

- Define task dependencies.
- Schedule ingestion workflows.
- Schedule dbt transformations.
- Monitor task execution.
- Retry eligible failed tasks.
- Record execution logs.
- Support controlled backfills.
- Report pipeline failures.

## 17. Business Intelligence

### Technology

Tableau

### Purpose

Transform curated analytical datasets into actionable
business insights.

### Planned Dashboards

- Executive Business Overview.
- Revenue and Financial Performance.
- Customer Behavior and Retention.
- Restaurant Performance.
- Delivery Operations.
- Customer Support Performance.
- Geographic and Temporal Demand.

Dashboards will consume curated warehouse models rather
than directly querying operational application tables.

## 18. Data Quality and Monitoring

Data quality checks will be implemented across the
application, operational database, ingestion pipelines,
and warehouse.

### Application-Level Validation

- Required input fields.
- Valid input formats.
- Valid business operations.
- Authorization checks.

### Database-Level Validation

- Primary key uniqueness.
- Referential integrity.
- Required columns.
- Valid status values.
- Valid financial values.

### Pipeline-Level Validation

- Source record counts.
- Extracted record counts.
- Loaded record counts.
- Duplicate detection.
- Invalid record tracking.
- Checkpoint consistency.

### Warehouse-Level Validation

- Unique keys.
- Non-null fields.
- Valid relationships.
- Accepted values.
- Business rule consistency.
- Data freshness.
- Financial reconciliation.

## 19. Security Architecture

The system will implement:

- Secure password hashing.
- Backend authentication.
- Role-based access control.
- Resource-level authorization.
- Least-privilege database access.
- Secure environment configuration.
- Parameterized SQL queries.
- Administrative audit logging.
- Restricted analytical access.
- Minimization of personal information.

Application roles and PostgreSQL database roles serve
different purposes and will be managed separately.

Application roles determine what an application user
can do.

Database roles determine what a database connection
can access.

The application will not connect using unrestricted
database administrator privileges during normal operation.

## 20. Testing Strategy

### Technology

pytest and dbt tests

### Database Testing

- Constraint validation.
- Referential integrity.
- Transaction consistency.
- Invalid record rejection.

### Backend Testing

- Registration.
- Authentication.
- Authorization.
- Order creation.
- Restaurant and driver approvals.
- Delivery status transitions.
- Payment simulation.
- Refund processing.

### Pipeline Testing

- Full extraction.
- Incremental extraction.
- Duplicate prevention.
- Retry behavior.
- Checkpoint recovery.
- Source-to-target reconciliation.

### Warehouse Testing

- Fact table grain.
- Dimension uniqueness.
- Valid fact-to-dimension relationships.
- Business metric consistency.
- Transformation correctness.

## 21. Development Environment

### VS Code

Used for:

- Python development.
- API development.
- Data generation scripts.
- Data pipeline development.
- Configuration files.
- Automated tests.
- Project documentation.

### DBeaver

Used for:

- PostgreSQL development.
- SQL execution.
- Database inspection.
- Database debugging.
- Entity relationship diagrams.

### Git

Used for:

- Version control.
- Development history.
- Tracking architectural changes.
- Tracking database scripts.
- Managing project revisions.

### GitHub

Used for:

- Remote repository hosting.
- Portfolio presentation.
- Sharing documentation and source code.
- Future collaboration.

## 22. Containerization

### Technology

Docker and Docker Compose

### Purpose

Provide a reproducible development environment.

Containerization may include:

- PostgreSQL.
- FastAPI backend.
- Streamlit application.
- Apache Airflow.
- Data processing services.

Docker will be introduced after the core local
application and database workflows are understood.

## 23. Configuration Management

Application configuration will be managed using
environment variables.

Configuration may include:

- Database host.
- Database port.
- Operational database name.
- Warehouse database name.
- Database credentials.
- Authentication secrets.
- Pipeline configuration.
- Simulation settings.

Private configuration will not be committed to Git.

An example environment configuration file will be
provided without actual secrets.

## 24. Planned Repository Structure

deliveryiq/
    database/
        01_create_schemas.sql
        02_identity_tables.sql
        03_operational_tables.sql
        04_finance_tables.sql
        05_support_tables.sql
        06_audit_tables.sql
        07_indexes.sql
        08_permissions.sql
        09_seed_data.sql

    backend/
        main.py
        config.py
        database.py
        models/
        schemas/
        routes/
        services/
        security/
        scripts/
            create_admin.py

    frontend/
        app.py
        pages/

    data/
        generators/
        samples/
        raw/
        processed/

    pipelines/
        extract.py
        validate.py
        load.py
        utils/

    airflow/
        dags/

    warehouse/
        dbt_project.yml
        models/
            staging/
            intermediate/
            marts/
        tests/

    analytics/
        queries/
        dashboards/

    tests/
        test_database.py
        test_api.py
        test_pipeline.py

    docs/
        business_requirements.md
        architecture.md
        data_dictionary.md
        erd/

    README.md
    requirements.txt
    docker-compose.yml
    Dockerfile
    .env.example
    .gitignore

The repository structure will evolve as implementation
progresses.

## 25. Technology Selection Rationale

### PostgreSQL

Selected for relational database capabilities,
transaction management, constraints, SQL support,
and analytical processing capabilities.

### FastAPI

Selected for lightweight backend development,
structured validation, and automatic API documentation.

### Python

Selected for application logic, automation, simulation,
data ingestion, and testing.

### dbt

Selected for modular SQL transformations, data modeling,
testing, documentation, and lineage.

### Apache Airflow

Selected for scheduling, task dependency management,
pipeline monitoring, and retry handling.

### Tableau

Selected for interactive business intelligence and
analytical dashboard development.

### Docker

Selected for reproducible application environments.

## 26. Future Architecture Enhancements

### Apache Spark

May be introduced when data volumes or processing
requirements justify distributed computation.

### Apache Kafka

May be introduced when real-time event streaming
becomes a business requirement.

### Snowflake

May be introduced to demonstrate cloud-based
analytical warehousing.

### AWS

May be introduced for cloud storage, compute,
and application deployment.

### Terraform

May be introduced to provision and manage cloud
infrastructure using infrastructure as code.

Advanced technologies will not be introduced solely
to increase the number of tools in the project.

## 27. Implementation Principles

- Understand business requirements before implementation.
- Select technologies based on actual requirements.
- Build and validate components incrementally.
- Preserve data integrity throughout the data lifecycle.
- Document important technical decisions.
- Test functionality before adding complexity.
- Maintain version-controlled source code.
- Prioritize reliability, maintainability, and clarity.
## 28. Historical Data Management Strategy

DeliveryIQ will preserve historical information using
multiple techniques based on business and analytical
requirements.

### Transactional Snapshots

Preserve business values at the time of a transaction.

Examples:

- Item purchase price.
- Restaurant commission rate.
- Delivery fees.
- Service fees.
- Tax amounts.
- Discount amounts.
- Delivery address information.

Historical transaction values must not change when
current operational information changes.

### Operational History Tables

Preserve important business changes and events.

Examples:

- Menu item price changes.
- Restaurant profile changes.
- Restaurant commission rate changes.
- Order status changes.
- Delivery status changes.
- Support ticket status changes.
- Registration approval decisions.

Historical records will include effective timestamps
and responsible actors where applicable.

Current-state updates and their required history
records must maintain transactional consistency.

### Slowly Changing Dimension Type 1

Overwrite analytical dimension attributes when
historical versions are not required.

Examples:

- Spelling corrections.
- Non-historical data corrections.

### Slowly Changing Dimension Type 2

Preserve historical versions of analytical dimensions.

Examples:

- Restaurant name changes.
- Restaurant location changes.
- Restaurant cuisine changes.
- Other analytically significant attribute changes.

Historical dimension records will include:

- Surrogate key.
- Business key.
- Effective start timestamp.
- Effective end timestamp.
- Current record indicator.

Fact records must reference the appropriate historical
dimension version.

### Change Tracking and Extraction

The initial implementation will use:

- Application-level change tracking.
- Selective PostgreSQL triggers.
- Operational history tables.
- Timestamp-based incremental ingestion.
- dbt historical transformation models.

Important changes must be captured before extraction
to prevent information loss between pipeline runs.

Change Data Capture and event streaming may be
introduced in future versions.

### Design Principles

- Preserve historical financial accuracy.
- Avoid unnecessary historical duplication.
- Maintain transactional consistency.
- Protect sensitive information.
- Support historically accurate analytics.
- Select historical tracking methods based on
  business requirements.
