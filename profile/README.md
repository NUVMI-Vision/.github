<p align="center">
  <a href="https://nuvmi.vision/"><img src="https://nuvmi.vision/assets/nuvmi-original-cloud.png" width="86" alt="NUVMI Vision"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/banner.svg" alt="NUVMI Vision — Inteligência para ver. Clareza para agir." width="100%">
</p>

# NUVMI Vision

![NUVMI Vision — Development / Desenvolvimento](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/development-status.svg)

**Intelligent cloud video monitoring**

[Official website](https://nuvmi.vision/) · [Português](https://github.com/NUVMI-Vision/.github/blob/main/profile/README.pt-BR.md)

NUVMI Vision is a cloud video monitoring platform designed to bring video management, artificial intelligence, security operations and integrations into a unified ecosystem.

## Product scope

The development roadmap covers live video, recordings, camera management, geographic monitoring, video analytics, OCR/LPR, object detection, alerts, incident management, reporting and administration. Availability varies by module; this roadmap is not a statement of production readiness.

## Architecture direction

<table><tr><td align="center" width="300">🔵 <a href="https://nuvmi.vision/"><strong>Web</strong></a></td><td align="center" width="300">🔵 <a href="https://nuvmi.vision/"><strong>Mobile</strong></a></td><td align="center" width="300">🔵 <a href="https://nuvmi.vision/"><strong>Administration</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td colspan="3" align="center">🟦 <a href="https://nuvmi.vision/"><strong>API Gateway</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td align="center">🟢 <a href="https://nuvmi.vision/"><strong>Video and devices</strong></a></td><td align="center">🟢 <a href="https://nuvmi.vision/"><strong>Analytics and alerts</strong></a></td><td align="center">🟢 <a href="https://nuvmi.vision/"><strong>Integrations and notifications</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td colspan="3" align="center">🟣 <a href="https://nuvmi.vision/"><strong>AI engines</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td colspan="3" align="center">⚪ <a href="https://nuvmi.vision/"><strong>Data and media storage</strong></a></td></tr></table>

Public profile: blocks link to the institutional website; private destinations are omitted.

This diagram represents the intended logical architecture, not a verified deployment.

## Explore the ecosystem

Each layer has a distinct purpose. Follow the links in the table to explore the next logical connector. The flow is conceptual; the runtime integrations and availability are not verified.

![Proposed ecosystem map](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/ecosystem-map.svg)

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

## Engineering principles

- Versioned API contracts and technical documentation.
- Tenant isolation, role-based access and auditability.
- Privacy by design and responsible use of video analytics.
- Modular services, reusable libraries and consistent user experience.

## NUVMI OS

NUVMI OS is the AI-agent ecosystem supporting the development, documentation, maintenance and evolution of NUVMI Vision. It is distinct from the video monitoring product.

## Project status

In development. Implementation and availability must be verified against official technical documentation. Internal repositories and infrastructure details are intentionally omitted from this public-facing profile.

---

© 2026 NUVMI Vision · [nuvmi.vision](https://nuvmi.vision/)

[Visual documentation standard / Padrão visual](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) · [README template](https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md)
