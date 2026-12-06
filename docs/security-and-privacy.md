# HallSight Security, Safety & Privacy Boundaries

- **Zero Door Actuation (`ObserveOnly`):** The architecture provides no relay, lock, or door-control pathway. All access decisions remain human-operated.
- **No Silent Threshold Defaults:** Uncalibrated thresholds are explicitly rejected rather than falling back to unsafe guesses.
- **Single Database Owner:** Only `hall-control` holds PostgreSQL credentials; edge nodes operate with zero direct database access.
- **Authenticated Transport:** All API and edge-node traffic uses TLS / outbound mTLS with no development authentication bypasses.
- **Purpose-Limited Access & Audit Trails:** Sensitive views and actions require authorization, written reasons, and immutable audit records. Resident movement history is not exposed in the UI.
- **Biometric Template Sensitivity:** Face templates are sensitive and immutable if disclosed; every pilot requires strict legal, privacy, and third-party model-license review prior to deployment.

Report security concerns privately to **[info@syedsystems.dev](mailto:info@syedsystems.dev)** (48-business-hour SLA).
