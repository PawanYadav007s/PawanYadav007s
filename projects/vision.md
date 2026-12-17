[← All projects](../README.md#featured-projects) · 05 / 06 · [Next project →](design.md)

# Drive head vision system

**Python · PySide6 · KEYENCE IV4 · Siemens S7 · PostgreSQL**

The forward and reverse images of a drive head can arrive at different times. Taking the latest image from each camera could put two different parts in the same inspection record.

## My contribution

I built the capture and history workflow around the part identifier. The application groups the forward and reverse images for the same inspection and stores the PLC result with the record. The operator can see whether both images are available independently of the machine’s verdict.

![Demo showing the forward image for DH-0216 and a missing reverse image after two complete cycles](../assets/cases/vision.png)

*Recreated screen with fictional data.* DH-0216 has only a forward image. The reverse image from DH-0215 stays with the previous part. The missing image leaves a visible gap for the operator to investigate.

## Matching the inspection evidence

```mermaid
flowchart TD
    A["Forward image"] --> C["Match captures by part and cycle"]
    B["Reverse image"] --> C
    C --> D{"Both views available?"}
    D -->|Yes| E["Paired images"]
    D -->|No| F["Mark missing view"]
    E --> G[("PostgreSQL inspection record")]
    F --> G
    H["Siemens PLC"] -->|Part ID and verdict| G
    G --> I["PySide6 inspection history"]
```

I check two boundary cases in this workflow. A missing image must stay missing if the only available file belongs to another part. Two captures from the same cycle should still pair when the clock passes midnight.
