# HallSight Capabilities & Operator Workflows

## Evidence Correlation & Review
- Correlates gate camera observations (single-camera FACE model or multi-camera FACE + OVERHEAD model), enrolled resident identity records, and RFID credential reads.
- Presents five clear policy outcomes to authorized staff with explicit uncertainty indicators rather than silent pass/fail guesses.

## Operational Console (`hall-dashboard`)
- **Live Monitoring & Human Review:** Inspect active gate observations and correlate flagged events.
- **Enrollment & Calibration:** Manage authorized enrollment records and threshold calibration studies (uncalibrated defaults are explicitly rejected).
- **Audit & System Health:** Surface camera health, dropped frames, edge node status, and written-reason audit logs distinctly from finalized passage events.

## Signed Offline Pilot Packaging
- Targets x86-64 Linux appliances (Ubuntu 24.04 LTS reference host with NVIDIA GPU) with hash-pinned ONNX Runtime/model inventories and explicit lead approval before edge nodes receive galleries.
