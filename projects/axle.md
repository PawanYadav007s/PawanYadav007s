[← All projects](../README.md#featured-projects) · 03 / 06 · [Next project →](press.md)

# Rear axle assembly

**Python · PyQt6 · Siemens S7-1200 · PostgreSQL · Excel · PDF**

An overall failure tells an operator to investigate. A bolt position and its measured torque tell them where to start.

## My contribution

I connected the operator screen to the Siemens PLC and mapped live tightening results to individual fastener positions. I also built the history view so the quality team can retrieve an assembly by serial number and inspect its measurements after it leaves the station.

![Illustrative torque checks with bolt 12 below the example range and the other 11 within limits](../assets/cases/axle.png)

*Recreated screen with fictional data and limits.* On assembly AX-0128, bolt 12 reads 61 Nm against an example range of 68–76 Nm. The operator can identify the position directly, even though the preceding bolts passed.

## Two views of one assembly

```mermaid
flowchart TD
    A["Siemens S7-1200"] -->|Position and readings| B["Python acquisition worker"]
    B --> C["PyQt6 live bolt display"]
    B --> D["Assembly record with serial number"]
    D --> E[("PostgreSQL")]
    E --> F["Serial number lookup"]
    F --> G["Excel or PDF report"]
```

The operator needs the current bolt result immediately. The quality engineer needs the same detail later, tied to the correct assembly. Keeping the position with the reading supports both tasks.

[Explore the public rear axle showcase](https://github.com/PawanYadav007s/army-rear-axle-assembly-showcase)
