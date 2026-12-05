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

```mermaid
flowchart TD
  A[Web / Mobile / Administration] --> B[API Gateway]
  B --> C[Video and device services]
  B --> D[Analytics and alerts]
  B --> E[Integrations and notifications]
  D --> F[AI engines]
  C --> G[Data and media storage]
  F --> G
```

This diagram represents the intended logical architecture, not a verified deployment.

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
