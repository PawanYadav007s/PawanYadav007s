[← All projects](../README.md#featured-projects) · 02 / 06 · [Next project →](axle.md)

# Dot pin marking

**Python · PyQt6 · Siemens S7 · python-snap7 · Gravotech · PostgreSQL**

A marking station can make two attempts on the same part. Counting both attempts as finished parts would overstate production and hide the reason for the reprint.

## My contribution

I built the operator workflow for model selection, automatic marking and reprints. The application sends the marking text through the PLC and waits for a successful result before advancing the automatic sequence. It records each attempt with its serial number, mode and outcome.

![Demo showing an aborted automatic attempt and a successful reprint for part 042](../assets/cases/marking.png)

*Recreated screen with fictional data.* PART-042 appears twice. The first attempt stopped, and the operator completed a reprint using the same identifier. The history preserves both events.

## How a marking attempt is recorded

```mermaid
flowchart TD
    A["PyQt6 operator screen"] -->|Automatic or reprint| B["Marking text and part ID"]
    B --> C["Siemens PLC and marking station"]
    C --> D{"Station result"}
    D -->|OK| E["Record success"]
    D -->|Aborted or failed| F["Retain unsuccessful attempt"]
    E --> G[("PostgreSQL history")]
    F --> G
```

For troubleshooting, I can trace a serial number through its attempts and compare them with the alarm log. A PLC simulator lets me exercise the application without running the marking machine.
