<div align="center">
  <br />
  <a href="https://syedsystems.dev/products/hall-site">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/brand/hallsight-primary-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/brand/hallsight-primary-light.svg" />
      <img src="./assets/brand/hallsight-primary-light.svg" alt="HallSight (Hall Site) by Syed Systems" width="240" />
    </picture>
  </a>
  <p><strong>Observe. Correlate. Review. Observe-only institutional hall-entry evidence correlation and human review workspace by Syed Systems.</strong></p>
  <p>
    <strong><a href="https://syedsystems.dev/products/hall-site">Official Product Page</a></strong> &middot;
    <a href="https://syed-systems.github.io/products/hallsight/">GitHub Pages Showcase</a> &middot;
    <a href="./docs/features.md">Capabilities</a> &middot;
    <a href="./docs/architecture.md">Architecture</a> &middot;
    <a href="./docs/security-and-privacy.md">Security</a> &middot;
    <a href="./docs/faq.md">FAQ</a> &middot;
    <a href="./llms.txt">llms.txt</a>
  </p>
  <br />
</div>

<p align="center">
  <img src="./assets/brand/og-image.png" alt="HallSight (Hall Site)" width="100%" />
</p>

## What Is HallSight?

**HallSight** (*listed as **Hall Site** on syedsystems.dev*) is an observe-only institutional hall-entry evidence correlation and human review workspace engineered by **[Syed Systems](https://syedsystems.dev)** (division of **SMCTi**). It correlates gate camera observations, enrolled resident identity records, and presented RFID credentials into five transparent policy outcomes—surfacing uncertainty and system faults explicitly so authorized hall staff can review entries without automated door actuation.

> **Observe-Only by Design:** HallSight records evidence and uncertainty for human review. It **cannot unlock, lock, or deny a door** and is explicitly not an access-control, disciplinary, certified biometric, or liveness product. HallSight is currently a **research prototype / scoped institutional pilot**; thresholds remain uncalibrated until each institution completes its required calibration study.

## Official Destinations

| Resource | Destination | Notes |
| :--- | :--- | :--- |
| **Official Product Link** | **[https://syedsystems.dev/products/hall-site](https://syedsystems.dev/products/hall-site)** | Status: **Research Prototype / Scoped Pilot** |
| **GitHub Pages Showcase** | **[https://syed-systems.github.io/products/hallsight/](https://syed-systems.github.io/products/hallsight/)** | Static SSR overview with Schema.org JSON-LD. |
| **Parent Company Hub** | **[syedsystems.dev](https://syedsystems.dev)** &middot; **[Syed-Systems Org](https://github.com/Syed-Systems)** | Corporate disclosures (SMCTi), services, and sibling products. |
| **Source Code Policy** | Proprietary ([Syed Systems](https://syedsystems.dev)) | Public repository for verified documentation, architecture boundaries, compliance posture, and issue tracking. |

---

## Problems Solved & Design Priorities

- **Opaque black-box gate systems:** HallSight surfaces five transparent policy outcomes alongside explicit uncertainty and hardware fault visibility so authorized staff never mistake sensor drops for compliance events.
- **Unintended physical lockouts from automation:** Enforces a strict `ObserveOnly` hardware boundary—humans retain 100% of physical access and review decisions.
- **Fragile edge-to-server connectivity at campus entrances:** The Rust `hall-vision` edge process buffers finalized events in a disk-backed outbox and delivers them over outbound mTLS to `hall-control`.
- **Sensitive biometric & privacy governance:** Only `hall-control` connects to PostgreSQL; sensitive actions require authorization, written reasons, and audit logs; resident movement history is intentionally omitted from the operator UI.

---

## Documentation Index

- [`docs/features.md`](./docs/features.md) — Core capabilities and scope
- [`docs/architecture.md`](./docs/architecture.md) — System boundaries and technical stack
- [`docs/security-and-privacy.md`](./docs/security-and-privacy.md) — Security, privacy, and operational safeguards
- [`docs/faq.md`](./docs/faq.md) — Frequently asked questions
- [`llms.txt`](./llms.txt) & [`llms-full.txt`](./llms-full.txt) — Machine-readable summaries for AI search and assistants
- [`ROADMAP.md`](./ROADMAP.md) &middot; [`CHANGELOG.md`](./CHANGELOG.md) &middot; [`SECURITY.md`](./SECURITY.md) &middot; [`NOTICE.md`](./NOTICE.md)

---

## Corporate Operator & Contact

**HallSight** is engineered by **[Syed Systems](https://syedsystems.dev)**, the internal technology and engineering consultancy division of **Syed Monsur Construction Technology & ideas Ltd. (SMCTi)**, Dhaka, Bangladesh.

- Inquiries & Pilot Scoping: [https://syedsystems.dev/request-demo](https://syedsystems.dev/request-demo) &middot; [info@syedsystems.dev](mailto:info@syedsystems.dev)
- Corporate & Legal: [Corporate Information](https://syedsystems.dev/company/corporate-information) &middot; [Privacy Policy](https://syedsystems.dev/privacy) &middot; [Terms of Service](https://syedsystems.dev/terms) &middot; [Compliance Hub](https://syed-systems.github.io/legal/)
