[← All projects](../README.md#featured-projects) · 04 / 06 · [Next project →](vision.md)

# Seal press inspection

**Python · PyQt6 · Siemens S7 · PostgreSQL · Excel · PDF**

A press produces many readings during one stroke. The operator needs to see them live, while the inspection report needs one set of final readings for the completed cycle.

## My contribution

I separated background PLC polling from the PyQt6 display and the cycle recording logic. The interface updates as measurements change. The completion signal triggers the inspection record with force, probe readings and the result. The acknowledgement and reset sequence separates consecutive cycles.

![Fictional seal press cycle with a force of 18.6 kN and two probe readings within the illustrated limits](../assets/cases/press.png)

*Recreated screen with fictional data and limits.* Cycle SP-0042 passes all three checks. The recorded probe measurements let a reviewer see how close each value was to its limit.

## From live readings to a saved inspection

```mermaid
flowchart TD
    A["Siemens PLC"] --> B["Python polling worker"]
    B -->|Live measurements| C["PyQt6 display"]
    B -->|Cycle complete| D["Capture final force and probe values"]
    D --> E[("PostgreSQL inspection history")]
    D --> F["Cycle acknowledgement and reset"]
    E --> G["Search and export reports"]
```

A completion signal can stay high across several reads. Tracking the cycle state keeps those repeated reads from becoming extra inspection records.

[Explore the public seal press showcase](https://github.com/PawanYadav007s/seal-press-showcase)
