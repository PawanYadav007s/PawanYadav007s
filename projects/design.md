[← All projects](../README.md#featured-projects) · 06 / 06 · [First project →](erp.md)

# Design records

**Python · Flask · SQLAlchemy · SQLite · HTML · CSS · pandas · Excel**

When several design orders are open, the engineering team needs to know which drawings have been released and which orders still need attention.

## My contribution

I built a shared register for administrators and designers. An administrator enters the purchase order and project details. The designer adds the linked design record and release date. I added filters for client, project, designer and purchase order, along with an Excel export for reviews.

![Demo register showing two completed design releases and a test stand order awaiting release](../assets/cases/design.png)

*Recreated screen with fictional data.* Two orders have release dates. PO-0103 has none, so the test stand is the item to follow up on at the next review.

## From purchase order to release

```mermaid
flowchart TD
    A["Administrator enters purchase order"] --> B["Flask order register"]
    B --> C["Designer updates linked record"]
    C --> D[("SQLite via SQLAlchemy")]
    D --> E["Filter orders and design records"]
    E --> F["Review pending releases"]
    E --> G["Export to Excel with pandas"]
```

Linking each design record to the original order makes it possible to look up a specific release even when the same client has several projects in progress.
