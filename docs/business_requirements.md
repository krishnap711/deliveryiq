# DeliveryIQ Business Requirements

## 1. Business Objective

Develop a food delivery platform that connects customers,
restaurants, and delivery drivers while supporting
centralized platform administration, customer support,
financial operations, and data-driven decision-making.

The platform must generate reliable operational data that
can be processed into analytical datasets.

## 2. System Actors

The system will support the following actors:

- Customer
- Restaurant Owner
- Restaurant Staff
- Delivery Driver
- Customer Service Representative
- Platform Manager
- Data Analyst
- Data Engineer

Restaurant owners and restaurant staff will have different
permissions within restaurant-related operations.

## 3. User Registration and Authentication

### 3.1 Customer Registration

- Customers can create their own accounts.
- Customers must provide required registration information.
- Email addresses must be unique.
- Customers must create a password.
- Registration information must be validated.
- Successful registration creates a user account and
  customer profile.
- Customers receive the customer role automatically.
- Customers can log in and log out.
- Customers can update their profile information.
- Customers can manage multiple delivery addresses.

### 3.2 Driver Registration

- Drivers can create their own accounts.
- Drivers must submit required profile and vehicle details.
- New driver applications require manager approval.
- Application status must be recorded.
- Approval and rejection decisions must be recorded.
- Only approved and active drivers can accept deliveries.
- Drivers can update their availability status.

### 3.3 Restaurant Registration

- Restaurant owners can create their own accounts.
- Restaurant owners must submit restaurant information.
- New restaurant applications require manager approval.
- Approval status must be recorded.
- Rejection reasons must be recorded when applicable.
- Only approved and active restaurants can accept orders.
- Restaurant owners can manage their restaurant profiles.
- Authorized owners can invite restaurant employees.
- Restaurant employees can only manage authorized
  restaurant locations.

### 3.4 Internal Employee Registration

- Internal employee accounts must be authorized by
  the platform manager.
- Public users cannot register as internal employees.
- Internal roles include customer service representatives,
  data analysts, and data engineers.
- Employee permissions must depend on assigned roles.
- Employee accounts can be suspended or deactivated.

### 3.5 Authentication and Authorization

- Users must authenticate before accessing protected
  application resources.
- Passwords must be securely hashed before storage.
- Plaintext passwords must never be stored.
- Public registration must not grant privileged roles.
- Users must only access authorized resources.
- Suspended or inactive accounts must be restricted.
- Account creation must maintain transactional integrity.
- Authorization must be enforced by the backend.

## 4. Platform Administration

### 4.1 Initial Manager Account

- The system shall initially contain one platform manager.
- The initial manager account shall be created through
  a secure bootstrap process.
- Manager credentials must not be hardcoded.
- Public users cannot register as platform managers.
- The architecture must support additional authorized
  managers in the future.

### 4.2 Manager Responsibilities

The platform manager can:

- View and manage customer accounts.
- Approve or reject driver applications.
- Approve or reject restaurant applications.
- Suspend and reactivate authorized accounts.
- Create internal employee accounts.
- Assign authorized roles and permissions.
- Monitor restaurant operations.
- Monitor delivery operations.
- Monitor customer orders.
- Review payment transactions.
- Approve applicable refund requests.
- Monitor customer support tickets.
- View business performance reports.
- Review administrative audit logs.

### 4.3 Manager Restrictions

- The manager cannot access plaintext user passwords.
- The manager cannot arbitrarily modify completed
  financial transactions.
- The manager cannot erase audit history through
  the application.
- Administrative actions must follow business rules.
- Sensitive administrative actions must be audited.

## 5. Restaurant and Menu Management

- Restaurants must maintain business information.
- Each restaurant can offer multiple menu items.
- Each menu item belongs to one restaurant.
- Menu items must contain names, categories, and prices.
- Menu items may contain descriptions.
- Restaurants can update menu item prices.
- Restaurants can update menu item availability.
- Unavailable menu items cannot be ordered.
- Inactive restaurants cannot accept new orders.
- Historical order prices must remain unchanged when
  current menu prices change.

## 6. Order Management

### 6.1 Order Creation

- Customers can browse available restaurants.
- Customers can browse restaurant menus.
- Customers can place orders containing multiple items.
- Each order belongs to exactly one customer.
- Each order belongs to exactly one restaurant.
- Each order contains one or more order items.
- Customers must select a valid delivery address.
- The delivery address must belong to the customer.
- All ordered menu items must belong to the selected
  restaurant.
- Ordered quantities must be positive.

### 6.2 Order Pricing

The system must calculate and preserve:

- Item quantity.
- Item price at the time of purchase.
- Order subtotal.
- Delivery fee.
- Service fee.
- Tax amount.
- Discount amount.
- Total order amount.
- Applicable restaurant commission rate.

The total order amount is calculated as:

Total = Subtotal + Delivery Fee + Service Fee
        + Tax - Discount

The system must preserve historical pricing information.

### 6.3 Order Lifecycle

The proposed order statuses are:

- PENDING
- CONFIRMED
- PREPARING
- READY_FOR_PICKUP
- PICKED_UP
- DELIVERED
- CANCELLED

The system must:

- Maintain the current order status.
- Record historical status changes.
- Record when each status change occurred.
- Identify the responsible actor when applicable.
- Prevent invalid status transitions.
- Preserve cancelled and completed order records.

## 7. Delivery Management

- Each order can have at most one delivery record
  in the initial version.
- A delivery may initially have no assigned driver.
- Only approved and available drivers can receive
  delivery assignments.
- Drivers can view their assigned deliveries.
- Drivers can accept or reject assignments.
- Drivers can update delivery progress.
- Delivery assignment timestamps must be recorded.
- Pickup timestamps must be recorded.
- Completion timestamps must be recorded.
- Estimated delivery times must be preserved.
- Delivery distance must be recorded when available.
- Driver compensation must be recorded.
- Delivery status changes must follow business rules.

Live GPS tracking is outside the initial project scope.

## 8. Payment Management

- Each order can have multiple payment attempts.
- Each payment attempt belongs to one order.
- Payment amounts must be recorded.
- Payment methods must be recorded.
- Payment status must be recorded.
- Payment timestamps must be recorded.
- Failed payment attempts must be preserved.
- Duplicate successful charges must be prevented.
- Payment processing will be simulated.
- Real credit card information must not be collected.

Proposed payment statuses:

- PENDING
- SUCCESSFUL
- FAILED
- CANCELLED

## 9. Refund Management

- Refunds must reference an eligible payment.
- Customers can request refunds through customer support.
- Customer service representatives can investigate
  refund requests.
- Applicable refunds require manager approval.
- Refund amounts must be recorded.
- Refund reasons must be recorded.
- Refund status must be recorded.
- Approval and processing timestamps must be recorded.
- The approving employee must be recorded.
- Total completed refunds must not exceed the eligible
  payment amount.
- Refunds must preserve financial transaction history.

Proposed refund statuses:

- REQUESTED
- UNDER_REVIEW
- APPROVED
- REJECTED
- PROCESSED
- FAILED

## 10. Customer Support

### 10.1 Support Tickets

- Customers can submit support tickets.
- Tickets may reference relevant customer orders.
- Each ticket must contain a subject and description.
- Ticket categories and priorities must be recorded.
- Tickets can be assigned to customer service
  representatives.
- Representatives can investigate relevant orders,
  deliveries, payments, and refunds.
- Ticket messages must be preserved.
- Internal notes must be distinguished from
  customer-visible messages.
- Ticket status changes must be recorded.
- Ticket creation and resolution times must be recorded.
- Unresolved issues can be escalated to the manager.

### 10.2 Ticket Lifecycle

Proposed ticket statuses:

- OPEN
- ASSIGNED
- IN_PROGRESS
- WAITING_FOR_CUSTOMER
- ESCALATED
- RESOLVED
- CLOSED

### 10.3 Support Categories

Proposed categories include:

- Late delivery
- Missing items
- Incorrect order
- Food quality
- Payment issue
- Refund request
- Driver complaint
- Restaurant complaint
- Account issue

## 11. Reviews and Ratings

- Customers can review completed orders.
- Each completed order can receive at most one review
  in the initial version.
- Restaurant ratings must be recorded.
- Delivery ratings must be recorded.
- Ratings must use a defined numerical scale.
- Customers may provide written comments.
- Review creation and update timestamps must be recorded.
- Customers cannot review orders belonging to other users.

## 12. Role-Based Access Control

### Customer

Can access:

- Own profile and addresses.
- Available restaurants and menus.
- Own orders and delivery information.
- Own payments and refunds.
- Own support tickets and reviews.

Cannot access:

- Other customers' private information.
- Internal employee information.
- Platform-wide financial information.
- Administrative functions.

### Restaurant Owner and Staff

Can access:

- Authorized restaurant information.
- Authorized restaurant menus.
- Orders belonging to authorized restaurants.
- Information required for order preparation.
- Restaurant performance information, where authorized.

Cannot access:

- Competitor restaurant records.
- Customer payment credentials.
- Unrelated customer records.
- Platform-wide financial information.

### Delivery Driver

Can access:

- Own profile and availability.
- Assigned deliveries.
- Delivery information required to complete assignments.
- Own delivery earnings.

Cannot access:

- Unassigned customer information.
- Customer payment information.
- Other drivers' earnings.
- Administrative functions.

### Customer Service Representative

Can access:

- Assigned support tickets.
- Customer information required for investigation.
- Relevant orders and delivery records.
- Relevant payment and refund information.

Cannot access:

- User passwords.
- Unrelated private customer information.
- Unrestricted financial modification functions.
- Administrative role management.

### Platform Manager

Can access authorized platform-wide operational,
financial, administrative, and analytical information.

All sensitive administrative actions must be audited.

### Data Analyst

Can access:

- Curated analytical datasets.
- Aggregated business metrics.
- Authorized warehouse tables and views.
- Business intelligence reports.

Cannot access:

- Password hashes.
- Unnecessary personal information.
- Operational account modification functions.
- Unrestricted production database write access.

### Data Engineer

Can access:

- Authorized data sources.
- Pipeline infrastructure.
- Warehouse infrastructure.
- Data quality results.
- Pipeline execution logs.

Access must follow the principle of least privilege.

## 13. Audit and Security

- Administrative actions must be recorded.
- Role and permission changes must be recorded.
- Account suspension and activation must be recorded.
- Approval and rejection decisions must be recorded.
- Sensitive financial actions must be recorded.
- Audit records must identify the actor, action,
  affected resource, and timestamp.
- Audit records must be protected from unauthorized changes.
- Credentials must be stored securely.
- Secrets must not be committed to GitHub.

## 14. Data Generation

### 14.1 Interactive Application

The application must support user-generated data through:

- Account registration.
- Restaurant registration.
- Menu management.
- Order placement.
- Delivery management.
- Payment simulation.
- Customer support.
- Reviews and ratings.

### 14.2 Automated Simulation

The system must support automated generation of
synthetic transactional data.

The simulator should reproduce realistic patterns such as:

- Customer ordering behavior.
- Peak ordering hours.
- Weekend and weekday demand.
- Restaurant popularity.
- Delivery delays.
- Order cancellations.
- Payment failures.
- Refund requests.
- Customer support complaints.

Synthetic transactions must follow business rules.

Data generation must support configurable record volumes
and reproducible simulation runs.

## 15. Data Engineering Requirements

### 15.1 Data Ingestion

- Extract data from the operational database.
- Support initial full extraction.
- Support subsequent incremental extraction.
- Maintain ingestion checkpoints.
- Record pipeline execution metadata.
- Validate source records.
- Prevent duplicate warehouse records.
- Support safe pipeline retries.
- Track rejected or invalid records.
- Handle new and updated source records.

### 15.2 Data Transformation

- Standardize data formats.
- Apply consistent business definitions.
- Create reusable transformation models.
- Maintain historical information where required.
- Create fact and dimension tables.
- Validate relationships between analytical tables.
- Document transformation logic.

### 15.3 Data Quality

The system must validate:

- Primary key uniqueness.
- Required field completeness.
- Referential integrity.
- Valid status values.
- Valid financial amounts.
- Timestamp consistency.
- Duplicate records.
- Source-to-target reconciliation.
- Data freshness.

### 15.4 Pipeline Orchestration

- Schedule data ingestion workflows.
- Schedule transformation workflows.
- Manage task dependencies.
- Record task execution status.
- Retry eligible failed tasks.
- Monitor pipeline failures.
- Support controlled historical backfills.

## 16. Business Intelligence Requirements

The analytical platform must support the following areas.

### Revenue and Finance

- Gross order value.
- Platform revenue.
- Restaurant commissions.
- Delivery and service fees.
- Refund amounts.
- Payment success rates.
- Driver compensation.
- Estimated contribution margin.

### Customer Analytics

- New customer acquisition.
- Active customers.
- Repeat purchase rates.
- Customer retention.
- Average order value.
- Order frequency.
- Customer satisfaction.

### Restaurant Analytics

- Order volume by restaurant.
- Restaurant revenue.
- Popular menu items.
- Restaurant preparation time.
- Cancellation rates.
- Restaurant ratings.

### Delivery Analytics

- Average delivery duration.
- Median delivery duration.
- 90th percentile delivery duration.
- On-time delivery rate.
- Driver utilization.
- Delivery completion rate.
- Delivery delays.

### Customer Support Analytics

- Ticket volume.
- Ticket categories.
- Average resolution time.
- Median resolution time.
- Ticket backlog.
- Escalation rate.
- Refund request frequency.

### Demand Analytics

- Orders by hour.
- Orders by day.
- Orders by geographic area.
- Weekday and weekend demand.
- Seasonal demand patterns.

Metric definitions must be documented before dashboard
implementation.

## 17. Non-Functional Requirements

### Security

- Enforce authentication and authorization.
- Protect credentials and sensitive information.
- Apply the principle of least privilege.
- Maintain administrative audit records.

### Reliability

- Maintain transactional consistency.
- Prevent invalid business operations.
- Support safe retries and recovery.
- Preserve important historical records.

### Performance

- Use appropriate database indexes.
- Support efficient transactional queries.
- Support incremental data processing.
- Avoid unnecessary full-table processing.
- Separate transactional and analytical workloads logically.

### Maintainability

- Organize code into reusable modules.
- Maintain version-controlled database scripts.
- Document business and technical decisions.
- Implement automated tests.
- Maintain consistent naming conventions.

### Reproducibility

- Document application setup.
- Maintain dependency configuration.
- Provide synthetic data generation scripts.
- Use environment-based configuration.
- Support reproducible containerized environments.

## 18. Project Scope

### Initial Scope

- Functional backend application.
- Minimal interactive interface.
- User registration and authentication.
- Centralized platform administration.
- Restaurant and driver approvals.
- Order and delivery management.
- Simulated payments and refunds.
- Customer support workflows.
- Synthetic data generation.
- Batch data ingestion.
- Dimensional data warehouse.
- Automated transformations.
- Pipeline orchestration.
- Business intelligence dashboards.

### Outside Initial Scope

- Real payment processing.
- Real credit card storage.
- Live GPS tracking.
- Advanced route optimization.
- Production-grade identity verification.
- Advanced frontend design.
- Distributed streaming infrastructure.
- Large-scale cloud deployment.

These capabilities may be considered in future versions.
