[← All projects](../README.md#featured-projects) · 01 / 06 · [Next project →](marking.md)

# Enterprise ERP

**Python · Flask · SQLAlchemy · PostgreSQL · Bootstrap**

A sales order tells the factory how many units to build. Purchasing needs a different number. How many parts are still missing after the store team checks stock?

## My contribution

I connected sales orders, bills of materials and inventory in a Flask application. The stock check compares each component's required quantity with the available balance. Purchasing can raise a requisition for the shortage, and production can prepare a work order once the materials are available.

![Demo order for 24 frame kits with 18 mounting plates in stock and six still needed](../assets/cases/erp.png)

*Recreated screen with fictional data.* Order SO-1048 needs 24 mounting plates. The buyer needs to source six. Guide rails and bearings already cover the order.

## How an order reaches production

```mermaid
flowchart TD
    A["Sales order + bill of materials"] --> B["Flask calculates component quantities"]
    C[("PostgreSQL inventory")] --> D{"Enough of each component?"}
    B --> D
    D -->|No| E["Requisition for missing quantities"]
    E --> F["Receive stock and recheck"]
    F --> D
    D -->|Yes| G["Production work order"]
```

The check runs per component. Extra bearings cannot make up for a missing mounting plate, even if the total number of items in stock looks sufficient.

[Explore the public ERP demo](https://github.com/PawanYadav007s/erp-system-demo)
