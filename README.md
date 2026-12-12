# QNS Protocol Specification

**Quantum Name Service (QNS)** — A decentralized, quantum-secured domain system for Web 5.

## Overview

QNS resolves `.q` domains to Content-Identified Pointers (CIPs) through a globally distributed network of 200+ Points of Presence. Unlike traditional DNS, QNS provides:

- ⚡ **Instant propagation** — Seconds, not 24-48 hours
- 🔒 **Quantum-secure** — Post-quantum cryptography via ACL 3.0
- 🌐 **Censorship-resistant** — No central authority
- 💰 **Developer-friendly pricing** — From $9.99/year

## Documentation

| Document | Description |
|----------|-------------|
| [SPECIFICATION.md](SPECIFICATION.md) | Full protocol specification |
| [QNS-Protocol-Specification-v1.0.pdf](QNS-Protocol-Specification-v1.0.pdf) | PDF version for distribution |

## Quick Start (coming soon)

### Register a Domain

```bash
curl -X POST https://qns.cr8os.cloud/v1/register \
  -H "Content-Type: application/json" \
  -d '{"domain": "myapp.q"}'
```

### Resolve a Domain

```bash
curl https://qns.cr8os.cloud/v1/resolve/myapp.q
```

### JavaScript SDK

```javascript
import { QNS } from '@cr8os/qns-sdk';

const qns = new QNS();
const result = await qns.resolve('myapp.q');
console.log(result.cip); // QmXxxx...
```

## Pricing Tiers

Pleaase visit: https://my.quantumcloud.one for updated information.

## Browser Extension (coming soon)

Available for Chrome, Firefox, Edge, and Brave. Enables transparent `.q` domain resolution.

## Lineage and Seniority

QNS is the Wave 5 naming layer of the Afolabi Unified Framework wave ladder. The
complete published specification set — QNS Protocol v1.0, QDR Format v1.0, QDP
Framework, the wave-ladder context document and the repository reference index —
lives in [quantum-web-standards](https://github.com/aevov/quantum-web-standards).
This repository is the distribution copy of the QNS protocol specification.

Seniority anchors for the native `.q` naming line are kept in two public places:
the dated record in [quantum-lattice-cryptography](https://github.com/aevov/quantum-lattice-cryptography)
(dates read from the GitHub and Zenodo APIs, with the commands printed) and
WAVE-LADDER.md section 8 in quantum-web-standards. That repository was named
`qnc-native` until 2026-12-10, and `https://github.com/aevov/qnc-native` answers
301 to it; the Cargo package inside is still `qnc-native`.

Delineation: QNS belongs to the quantum web program — mesh-native naming over
classical infrastructure with post-quantum cryptography — not to the physical-layer
quantum internet program. The boundary, criteria table and intersection rules are
fixed in [quantum-internet/DELINEATION.md](https://github.com/aevov/quantum-internet/blob/main/DELINEATION.md).
No entanglement-level hardware operation is claimed for QNS. The post-quantum
signing path for QNS records is specified and graded in
[quantum-lattice-cryptography](https://github.com/aevov/quantum-lattice-cryptography):
15 test rows over the binding rule and a 5-mutant sweep of them, both run from a
clone of that repository. It is public to read and reading it is not a licence
grant -- its `LICENSE` is proprietary and its crate is not published to crates.io.

The wave ladder those anchors sit on formalises a position stated as seven papers in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution record
names Ifá cosmology as the root; the same papers are pages at
[spaces/wpwakanda/philosophy-of-intelligence](https://huggingface.co/spaces/wpwakanda/philosophy-of-intelligence).
The condition set that turns the position into a checkable claim is
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence). The order is the direction of
derivation: the position, then the conditions, then this specification.

## Standards Track

QNS is pending submission to IETF for standardization as part of the Quantum Web (Web 5) initiative.

## Published pages

The protocol document this repository distributes is rendered as pages at
[spaces/wpwakanda/qns](https://huggingface.co/spaces/wpwakanda/qns), served from
https://wpwakanda-qns.static.hf.space: an index of what the specification defines and which layer it belongs
to, a records page for the QDR signing rule, and a seniority page with the dated anchors. The sibling records
for the rest of the stack are [spaces/wpwakanda/quantum-web](https://huggingface.co/spaces/wpwakanda/quantum-web)
and [spaces/wpwakanda/quantum-internet](https://huggingface.co/spaces/wpwakanda/quantum-internet); the estate
index is [spaces/wpwakanda/aevov-site](https://huggingface.co/spaces/wpwakanda/aevov-site).

The index and seniority pages restate the documents in this repository. The signing rule on the records page
is specified and graded in
[aevov/quantum-lattice-cryptography](https://github.com/aevov/quantum-lattice-cryptography). The pages add no
claim. The derivation order the estate records is the position in
[aevov/philosophy-of-intelligence](https://github.com/aevov/philosophy-of-intelligence), whose attribution
record names Ifá cosmology as the root, then the condition set in
[aevov/physics-of-intelligence](https://github.com/aevov/physics-of-intelligence) that formalises it, then the
records these pages render.

## License

This specification is released under the **Polyform Non-Commercial License 1.0.0**. 

**Permitted Purposes**: Personal use, research, education, and public service.
**Restricted Purposes**: Commercial exploitation, corporate products, or for-profit utilization without a Sovereign Grant from Cr8OS Cloud.


## Links (coming soon)

- **Cr8OS Cloud**: https://cr8os.cloud
- **QuantumCloud**: https://quantumcloud.one
- **Documentation**: https://docs.qns.cr8os.cloud

---

*© 2026 Cr8OS Cloud. All rights reserved.*
