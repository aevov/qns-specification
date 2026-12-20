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

Delineation: QNS is the naming layer of the quantum web program — mesh-native
`.q` resolution over the AFT-Q phase-locked orbital mesh, secured by post-quantum
signatures — and it is a distinct layer from the physical-layer quantum internet
program, whose channels it is written to ride. Both layers are one architecture.
The boundary, criteria table and intersection rules are
fixed in [quantum-internet/DELINEATION.md](https://github.com/aevov/quantum-internet/blob/main/DELINEATION.md).
QNS carries the estate's quantum-native architecture at the application layer: the
mirror relation of Quantum Mirror Theory (Zenodo `10.5281/zenodo.18407686`) on the
base-20 qudit carrier H₂₀ = ℂ²⁰, the coupling law of Resonance Physics (Zenodo
`10.5281/zenodo.18913463`), and the AFT compression engines. Entanglement
distribution is the infrastructure layer's function, named in that delineation.
The post-quantum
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

Above those records sits the estate's platform designation, published as
[aevov/opensi](https://github.com/aevov/opensi) and directed on 14 December 2026. Its
[DESIGNATION.md](https://github.com/aevov/opensi/blob/aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5/DESIGNATION.md) is
read at commit `aa7a1563f2d8d1ef77b25a49697bbaef4a5813d5` as 8,681 bytes hashing to sha256
`4729526054c47d4c81049bf98a242c8a1951a60fdf3ca863ce7be3954190a7d7`, and the copy served from
`raw.githubusercontent.com/aevov/opensi/main/DESIGNATION.md` read the same bytes and the same digest on
2026-12-14. The same record is pages at
[spaces/wpwakanda/opensi](https://huggingface.co/spaces/wpwakanda/opensi), served as
[index.html](https://wpwakanda-opensi.static.hf.space/index.html) and
[conditions.html](https://wpwakanda-opensi.static.hf.space/conditions.html). This repository is the naming layer,
which makes this the naming layer the designation's route runs through: the name's forms under this specification are
`opensi.q` and `opensi.quantum`, whose register and resolve calls are the two endpoints in the Quick Start above, and a
conventional browser does not resolve either one without the extension named at `README.md:53`. The native
browser that would remove that requirement is a roadmap row in `SPECIFICATION.md:1107`, not a shipped path. The
estate holds none of the conventional labels for the name. Of the seven `opensi` labels under conventional
top-level names read on 2026-12-14 — `.com`, `.io`, `.ai`, `.net`, `.org`, `.dev`, `.app` — all seven
answer at registrations this estate does not hold, which is the read published with its date and its control asks
in that record's NAME-INVENTORY.md. The designation asserts a definition and not an exclusion: it prints a status
on every row of the condition set it routes to, and it states that general, commercial and political use of the
words "open" and "SI" by others is not contested.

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
