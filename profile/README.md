<p align="center">
  <a href="https://nuvmi.vision/"><img src="https://nuvmi.vision/assets/nuvmi-original-cloud.png" width="86" alt="NUVMI VISION official brand mark"></a>
</p>

# NUVMI VISION

<p align="center"><strong>Intelligent cloud video surveillance</strong></p>

<p align="center">
  <a href="README.md"><strong>English</strong></a>
  &nbsp;·&nbsp;
  <a href="README.pt-BR.md">Português (Brasil)</a>
  &nbsp;·&nbsp;
  <a href="https://nuvmi.vision/">Official site</a>
  &nbsp;·&nbsp;
  <a href="https://nuvmi-vision.github.io/.github/">NIVS dashboard</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md">Visual standard</a>
</p>

![NUVMI Vision development status](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/development-status.svg)

*Static, versioned status card. Text alternative: development phase; progress not measured;
evidence-based status; no production-readiness claim.*

---

## Objective

**NUVMI Vision** is NUVMI's intelligent video surveillance platform, delivered as a cloud
service. It brings live video, cameras, cloud recordings and AI-assisted analysis into a
single environment, so an operation can move from image to action.

**NUVMI OS** is the ecosystem of AI agents that supports the development, maintenance,
documentation and evolution of that platform. It is the engineering layer behind NUVMI
Vision: the place where product knowledge is written down, kept current and turned into
changes that can be reviewed.

This repository is the **public, institutional profile** of that work. The interfaces
presented on [nuvmi.vision](https://nuvmi.vision/) and in the
[interactive demo](https://nuvmi.vision/demos/sistema.html) are **illustrative** and use
example images and example data. Nothing on this page states that a given capability is
running in production, certified or homologated.

---

## Status card

| Measure | Value | Denominator | Date | Evidence |
|---|---|---|---|---|
| Functional progress | **Not measured** | No functional acceptance criteria defined yet | 2026-12-05 | [Visual standard](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) |
| Capability categories with a public source | **16 / 16 (100 %)** | 16 categories defined in this table | 2026-12-05 | Capability table below |
| Demo navigation surface | **20 entries in 6 groups** | 37 registered interface paths in the demo | 2026-12-05 | [Interactive demo](https://nuvmi.vision/demos/sistema.html) |
| Reference denominator of the platform | **110 / 110 desktop · 111 / 111 mobile — coverage not measured** | Approved DEV reference, not verified against this demo | 2026-12-05 | [Platform](https://nuvmi.vision/plataforma.html) |
| Public repositories confirmed | **1** (`.github`, public) | Anonymous organization API | 2026-12-05 | [NUVMI-Vision](https://github.com/NUVMI-Vision) |

> **Reading the metric.** A percentage is `criteria proven / criteria defined × 100`. Where
> there is no denominator or no evidence, the value stays **Not measured**. A published
> document is not implemented code, and a demo screen is not a deployed service.
> Historical percentages are not reused as current state.

---

## Architecture in blocks

![Proposed logical architecture of NUVMI Vision](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/architecture.svg)

*Text alternative: experience layer (web, mobile, administration) above an API gateway;
below it platform services (video and devices, analytics and alerts, integrations and
notifications), AI engines, and data and media storage.*

**[Open the interactive architecture](https://nuvmi-vision.github.io/.github/#arquitetura)**

**Status of these blocks: _proposed_.** The diagram above describes the intended logical
architecture. It is **not** a verified deployment, and it does not assert a runtime data
flow, a backend, workers, databases or integration endpoints — none of which is evidenced
by the sources available for this publication.

### Published surface — logical grouping

Mermaid below is a **complementary technical source** for the logical groups of published
material. It groups what is public; it does not describe runtime behaviour.

```mermaid
graph TD
  subgraph PUB["Public — published surface"]
    SITE["Institutional site<br/>nuvmi.vision"]
    DEMO["Interactive demo<br/>illustrative examples"]
    NIVS["NIVS dashboard<br/>GitHub Pages"]
    REPO[".github<br/>this public profile"]
  end

  subgraph STD["Public — standards and templates"]
    VS["VISUAL-STANDARD.md"]
    RT["README-TEMPLATE.md"]
    DOCS["docs/ — interactive HTML<br/>inline SVG"]
  end

  subgraph RESTRICTED["Private — restricted access"]
    PRIV["Internal documentation and<br/>contract repositories<br/>names and destinations<br/>not published here"]
  end

  subgraph PENDING["Not evidenced as existing"]
    BE["Backend services"]
    WK["Workers"]
    DB["Databases"]
    INT["Integration endpoints"]
  end

  REPO --> SITE
  REPO --> DEMO
  REPO --> NIVS
  REPO --> STD
  REPO --> PRIV
  REPO -. "describes, pending" .-> PENDING

  classDef pending stroke-dasharray: 5 5,opacity:0.75;
  classDef restricted stroke-dasharray: 3 3,opacity:0.85;
  class BE,WK,DB,INT pending;
  class PRIV restricted;
```

The dashed groups are intentionally empty of confirmed components. Runtime services,
background workers, databases and integration endpoints are **not** evidenced by the
sources available for this publication, so they remain explicitly pending instead of being
drawn as existing.

### Capability groups in the official demo

The demo's own navigation is grouped as below. This is a description of the demonstrative
interface's menu structure — not of a deployed architecture.

```mermaid
graph TD
  OP["Operation"]
  GE["Management"]
  AN["Analytics"]
  PH["Phone AI"]
  IN["Infrastructure"]
  AD["Administration"]

  OP --> O1["Overview · Map · Live · Recordings · Alerts · Mosaics"]
  GE --> G1["Cameras · Users and access · Perimeters"]
  AN --> A1["Facial · Objects · Loss prevention · OCR / LPR · Machine Learning"]
  PH --> P1["AI management"]
  IN --> I1["Storage · Server status"]
  AD --> D1["SaaS resellers · SaaS companies · E-mail and security"]
```

---

## Capabilities by category

Every category carries an explicit status. The status describes **where the evidence is**,
never a deployment claim.

| Status | Meaning |
|---|---|
| **Announced / demonstrated** | Presented on the official site or in the official interactive demo, with example data. |
| **Documented development** | Described in the published documentation of this organization. |
| **Planned / proposed** | Explicitly identified as a proposal or an intended architecture. |
| **Not verified** | No public or authorized source was found; kept visible and open. |

| # | Category | Capability | Status | Evidence |
|---|---|---|---|---|
| 1 | Live video | Live view, mosaics and multi-camera layouts | Announced / demonstrated | [Platform](https://nuvmi.vision/plataforma.html), [Mobile app](https://nuvmi.vision/app), demo screens *Live* and *Mosaics* |
| 2 | Cameras | Camera inventory, per-unit organization, per-camera configuration | Announced / demonstrated | [How it works](https://nuvmi.vision/como-funciona), demo screens *Cameras* and *Camera detail* |
| 3 | Cloud recordings | Cloud recording, timeline navigation, storage surface | Announced / demonstrated | [Platform](https://nuvmi.vision/plataforma.html), demo screens *Recordings* and *Storage* |
| 4 | Maps | Map view of camera locations and status | Announced / demonstrated | [Platform](https://nuvmi.vision/plataforma.html), demo screen *Map* |
| 5 | AI / analytics | Detection rules, areas of interest, rule configuration | Announced / demonstrated | [Analytics](https://nuvmi.vision/solucoes/analytics.html), demo screens *Perimeters* and *Perimeter detail* |
| 6 | OCR / LPR | License plate reading associated with the capture point and time | Announced / demonstrated | [LPR / OCR](https://nuvmi.vision/solucoes/lpr-ocr), demo menu entry *OCR / LPR* |
| 7 | Objects | Object detection with camera and time | Announced / demonstrated | Demo menu entry *Objects*, demo sample model *Object detection* |
| 8 | Machine learning | Model management and reference samples | Announced / demonstrated | Demo screens *Machine Learning* and *Model* |
| 9 | Alarm rules | Perimeters, detection rules, alert queue and severity | Announced / demonstrated | [Analytics](https://nuvmi.vision/solucoes/analytics.html), demo screens *Perimeters* and *Alerts* |
| 10 | Occurrences | Occurrence record with image, camera, time and status | Announced / demonstrated | [How it works](https://nuvmi.vision/como-funciona), demo menu entry *Alerts* |
| 11 | Phone AI | Conversational assistant, configuration and call history | Announced / demonstrated | Demo screens *Phone AI*, *Assistant configuration*, *Call detail* |
| 12 | Reports / indicators | Server utilization indicators | Announced / demonstrated | Demo screen *Server status* |
| 12 | Reports / indicators | Consolidated management reporting module | **Not verified** | No public or authorized source found |
| 13 | Integrations / webhooks | Delivery of platform events to other systems through an API | Announced / demonstrated | [How it works](https://nuvmi.vision/como-funciona) — integration step |
| 13 | Integrations / webhooks | Webhook delivery | **Not verified** | No public or authorized source found |
| 14 | Multi-tenant | Multi-company (SaaS) operation, companies and reseller network | Announced / demonstrated | [Privacy policy](https://nuvmi.vision/privacidade), demo menu entries *SaaS companies* and *SaaS resellers* |
| 15 | Security / audit | Access profiles, restricted areas, e-mail and security settings, auditable event consultation | Announced / demonstrated | [Privacy policy](https://nuvmi.vision/privacidade), [Terms of use](https://nuvmi.vision/termos-de-uso), demo screens *Access profiles* and *E-mail and security* |
| 16 | Commercial / operational management | SaaS companies, reseller network, per-company camera allocation | Announced / demonstrated | Demo menu entries *SaaS companies* and *SaaS resellers* |

### Public documentation surface

| Artifact | Status | Evidence |
|---|---|---|
| Organizational visual standard | Documented development | [VISUAL-STANDARD.md](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) |
| README template | Documented development | [README-TEMPLATE.md](https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md) |
| Interactive architecture (inline SVG) | Documented development | [docs/architecture.html](https://github.com/NUVMI-Vision/.github/blob/main/docs/architecture.html) |
| Logical architecture blocks | Planned / proposed | [architecture.svg](https://github.com/NUVMI-Vision/.github/blob/main/assets/architecture.svg) |
| Ecosystem map | Planned / proposed | [ecosystem-map.svg](https://github.com/NUVMI-Vision/.github/blob/main/assets/ecosystem-map.svg) |

> The demo labels its own detail pages, forms and settings as **UX proposals awaiting
> review**, and states that real integrations depend on the platform API contracts. Those
> items are therefore treated here as *Planned / proposed*, not as delivered functionality.

---

## Explore the ecosystem

Each layer has a distinct responsibility. Follow the links in the table to explore the
next logical connector. The flow is conceptual; runtime integrations and availability are
not verified.

| Layer | What it does | Next connector |
|---|---|---|
| <a name="experience"></a> Experience | Web, mobile and administration present the user's workflows and operational views. | [APIs](#apis) |
| <a name="apis"></a> APIs | The gateway is the proposed boundary for requests and domain contracts; integrations connect authorized external systems. | [Services](#services) |
| <a name="services"></a> Services | Video, analytics, alerts and notifications isolate particular product responsibilities. | [AI engines](#engines) or [outcomes](#outcomes) |
| <a name="engines"></a> AI engines | Planned reusable AI processing for video analytics and related domains. | [Data](#data) |
| <a name="data"></a> Data | Proposed organization of media, events and metadata; actual storage technology is pending inventory. | [Outcomes](#outcomes) |
| <a name="outcomes"></a> Outcomes | Results return to authorized interfaces as operational views, alerts, reports or integrations. | [Experience](#experience) |
| Reusable foundation | Design system, templates and libraries support consistent development across components. | [Experience](#experience) |
| Platform | Infrastructure and automation support development and planned operations. | [Governance](#governance) |
| <a name="governance"></a> Governance | Documentation records evidence, standards and decisions; NUVMI OS supports their evolution. | [Engineering principles](#engineering-principles) |

---

## Engineering principles

- Versioned API contracts and technical documentation.
- Tenant isolation, role-based access and auditability.
- Privacy by design and responsible use of video analytics.
- Modular services, reusable libraries and consistent user experience.

---

## NUVMI OS

NUVMI OS is the AI-agent ecosystem supporting the development, documentation, maintenance
and evolution of NUVMI Vision. It is distinct from the video monitoring product.

---

## Repository inventory

Only repositories whose existence and institutional responsibility are authorized for
public publication are listed here.

| Repository | Category | Institutional responsibility | Technology | State | Link |
|---|---|---|---|---|---|
| `.github` | Public profile | Institutional presentation of NUVMI Vision and NUVMI OS: this README in English and Brazilian Portuguese, the public visual standard, the README template and the interactive documentation | Markdown, Git, SVG, HTML, Mermaid | Public | [NUVMI-Vision/.github](https://github.com/NUVMI-Vision/.github) |

The organization also holds **private repositories** for internal documentation and for
platform contracts. Their **access is restricted by authorization**, and their names,
destinations, contents and state are deliberately **not published here**. Internal
routes, hosts, endpoints, identifiers and credentials are out of scope for a public
profile.

> An anonymous `404` for a private repository is indistinguishable from a repository that
> does not exist. Nothing on this page asserts either.

---

## Operational status and blockers

| Item | State | Evidence |
|---|---|---|
| Public profile published | Published | [NUVMI-Vision/.github](https://github.com/NUVMI-Vision/.github), branch `main` |
| Interactive documentation hosted | Published | [nuvmi-vision.github.io/.github](https://nuvmi-vision.github.io/.github/) |
| Functional execution and availability | **Not measured** | No acceptance criteria and no authorized runtime evidence |
| Private repository inventory | **Restricted** | Authorized access only |
| Backend, workers, databases, integration endpoints | **Pending** | Not evidenced by any source available for this publication |

---

## Next step

**Establish the functional acceptance criteria and their denominator**, so that
*Functional progress* can move from *Not measured* to a measured value with evidence —
without changing the meaning of the published percentages.

---

## Resources

| Resource | Description | Availability |
|---|---|---|
| [nuvmi.vision](https://nuvmi.vision/) | Institutional site | Public |
| [Platform](https://nuvmi.vision/plataforma.html) | Platform overview | Public |
| [How it works](https://nuvmi.vision/como-funciona) | From camera to alert | Public |
| [Interactive demo](https://nuvmi.vision/demos/sistema.html) | Illustrative interface with example data | Public |
| [NIVS dashboard](https://nuvmi-vision.github.io/.github/) | Interactive visual navigation | Public |
| [Mobile app](https://nuvmi.vision/app) | Mobile access | Public |
| [Privacy policy](https://nuvmi.vision/privacidade) | Data processing, roles under the LGPD, biometric data | Public |
| [Terms of use](https://nuvmi.vision/termos-de-uso) | Scope of use, responsibilities and limitations | Public |
| [Visual standard](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) | Organizational visual standard | Public |
| [README template](https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md) | Reference structure for component READMEs | Public |

---

## Notes

- This README describes **capabilities and their evidence**, not a running system. It makes
  no claim of functional execution, certification, homologation or production deployment.
- Demonstration data — camera names, plates, faces, events and metrics — is fictional. No
  image, biometric record, plate or real personal name is published here.
- No credentials, tokens, internal hosts, internal endpoints, personal data or private
  repository content are published here.
- Brand assets are referenced from the official site and are not redrawn or altered.
- This page follows the [official visual standard](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md):
  versioned static SVG, no JavaScript, no external badge services, and a text alternative
  for every graphic.

---

<p align="center"><sub>© 2026 NUVMI Vision · <a href="https://nuvmi.vision/">nuvmi.vision</a></sub></p>

<p align="center"><sub><a href="https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md">Visual documentation standard / Padrão visual</a> · <a href="https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md">README template</a></sub></p>
