# HallSight System Architecture

```mermaid
flowchart LR
    Staff["Authorized Staff Browser"] -- "HTTPS" --> Dashboard["hall-dashboard
(Next.js Operator UI)"]
    Dashboard -- "HTTPS" --> Control["hall-control
(Rust Loco: auth · policy · integrity · audit)"]
    Control --- DB[("PostgreSQL
Private to hall-control")]
    Cam["Gate Camera(s) + RFID"] --> Vision["hall-vision
(Rust Edge Node · Disk-Backed Outbox)"]
    Vision -- "Outbound mTLS" --> Gateway["Authenticated Node Gateway"]
    Gateway --> Control
```

## Component Boundaries
| Component | Responsibility |
| :--- | :--- |
| **`hall-dashboard`** | Next.js operator interface for live monitoring, review, enrollment, calibration, audit, and system health. |
| **`hall-control`** | Rust Loco service acting as the single database owner for persistence, authentication, policy evaluation, integrity, gallery management, and audit logs. |
| **`hall-vision`** | Plain Rust edge node for cameras, detection, recognition, passage fusion, and disk-backed durable event delivery. Holds no database and exposes no web listener. |
| **`hall-shared`** | Shared Rust wire-contract types from which dashboard TypeScript types are generated. |
