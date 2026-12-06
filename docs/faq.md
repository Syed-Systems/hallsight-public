# HallSight Frequently Asked Questions

### Can HallSight open, lock, or deny access at a university hall door?
No. HallSight is strictly **observe-only by design** (`ObserveOnly`). It records and correlates camera, identity, and RFID evidence for human staff review and has zero door-actuation capability.

### Is HallSight a production commercial access-control product?
No. HallSight is a research prototype and scoped institutional pilot workspace. Each deployment requires calibration studies, hardware qualification, privacy review, and model-licensing review.

### How does HallSight handle network outages at a gate?
The Rust `hall-vision` edge process stores finalized events in a local disk-backed outbox and delivers them reliably over authenticated outbound mTLS once connectivity is available, surfacing any faults visibly.

### How can an institution inquire about a pilot?
Contact **[Syed Systems](https://syedsystems.dev/request-demo)** or email **[info@syedsystems.dev](mailto:info@syedsystems.dev)**.
