<p align="center">
  <a href="https://nuvmi.vision/"><img src="https://nuvmi.vision/assets/nuvmi-original-cloud.png" width="86" alt="NUVMI Vision"></a>
</p>

<p align="center">
  <img src="https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/banner.svg" alt="NUVMI Vision — Inteligência para ver. Clareza para agir." width="100%">
</p>

# NUVMI Vision

![NUVMI Vision — Development / Desenvolvimento](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/development-status.svg)

**Videomonitoramento inteligente em nuvem**

[Site oficial](https://nuvmi.vision/) · [English](https://github.com/NUVMI-Vision/.github/blob/main/profile/README.md)

A NUVMI Vision é uma plataforma de videomonitoramento em nuvem concebida para integrar gerenciamento de vídeo, inteligência artificial, operações de segurança e integrações em um ecossistema unificado.

## Escopo do produto

O plano de desenvolvimento contempla vídeo ao vivo, gravações, gerenciamento de câmeras, mapas, analíticos de vídeo, OCR/LPR, detecção de objetos, alertas, ocorrências, relatórios e administração. A disponibilidade varia por módulo.

## Arquitetura proposta

<table><tr><td align="center" width="300">🔵 <a href="https://nuvmi.vision/"><strong>Web</strong></a></td><td align="center" width="300">🔵 <a href="https://nuvmi.vision/"><strong>Mobile</strong></a></td><td align="center" width="300">🔵 <a href="https://nuvmi.vision/"><strong>Administração</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td colspan="3" align="center">🟦 <a href="https://nuvmi.vision/"><strong>API Gateway</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td align="center">🟢 <a href="https://nuvmi.vision/"><strong>Vídeo e dispositivos</strong></a></td><td align="center">🟢 <a href="https://nuvmi.vision/"><strong>Analíticos e alertas</strong></a></td><td align="center">🟢 <a href="https://nuvmi.vision/"><strong>Integrações e notificações</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td colspan="3" align="center">🟣 <a href="https://nuvmi.vision/"><strong>Engines de IA</strong></a></td></tr><tr><td colspan="3" align="center">↓</td></tr><tr><td colspan="3" align="center">⚪ <a href="https://nuvmi.vision/"><strong>Armazenamento de dados e mídia</strong></a></td></tr></table>

Perfil público: os blocos apontam ao site institucional; destinos privados são omitidos.

O diagrama representa a arquitetura lógica pretendida, não uma implantação comprovada.

## Explore o ecossistema

Cada camada tem uma responsabilidade própria. Siga os links na coluna de próximo conector para entender como a plataforma se organiza. As conexões são conceituais; integração operacional e disponibilidade ainda não foram comprovadas.

![Mapa proposto do ecossistema](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/ecosystem-map.pt-BR.svg)

| Camada | O que faz | Próximo conector |
|---|---|---|
| <a name="experiencia"></a> Experiência | Web, mobile e administração apresentam os fluxos e a visão operacional do usuário. | [APIs](#apis) |
| <a name="apis"></a> APIs | O gateway é a fronteira proposta para requisições e contratos; integrações conectam sistemas externos autorizados. | [Serviços](#servicos) |
| <a name="servicos"></a> Serviços | Vídeo, analíticos, alertas e notificações separam responsabilidades do produto. | [Engines de IA](#engines) ou [Resultados](#resultados) |
| <a name="engines"></a> Engines de IA | Processamento de IA reutilizável previsto para analíticos de vídeo e outros domínios. | [Dados](#dados) |
| <a name="dados"></a> Dados | Organização proposta de mídia, eventos e metadados; tecnologias de persistência pendentes de inventário. | [Resultados](#resultados) |
| <a name="resultados"></a> Resultados | Resultados retornam às interfaces autorizadas como painéis, alertas, relatórios ou integrações. | [Experiência](#experiencia) |
| Base reutilizável | Design system, templates e bibliotecas padronizam o desenvolvimento. | [Experiência](#experiencia) |
| Plataforma | Infraestrutura e automação apoiam o desenvolvimento e as operações previstas. | [Governança](#governanca) |
| <a name="governanca"></a> Governança | Documentação registra evidências, padrões e decisões; NUVMI OS apoia sua evolução. | [Princípios de engenharia](#princípios-de-engenharia) |

## Princípios de engenharia

- Contratos de API e documentação versionados.
- Isolamento entre empresas, permissões e auditoria.
- Privacidade desde a concepção e uso responsável dos analíticos.
- Serviços modulares e experiência de usuário consistente.

## NUVMI OS

Ecossistema de agentes de IA que apoia o desenvolvimento, documentação, manutenção e evolução da NUVMI Vision, distinto da plataforma de videomonitoramento.

## Status

Em desenvolvimento. A disponibilidade das funcionalidades deve ser confirmada na documentação técnica oficial. Repositórios privados e detalhes internos foram omitidos desta apresentação pública.

---

© 2026 NUVMI Vision · [nuvmi.vision](https://nuvmi.vision/)

[Visual documentation standard / Padrão visual](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) · [README template](https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md)
