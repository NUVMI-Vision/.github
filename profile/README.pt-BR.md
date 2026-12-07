<p align="center">
  <a href="https://nuvmi.vision/"><img src="https://nuvmi.vision/assets/nuvmi-original-cloud.png" width="86" alt="Marca oficial NUVMI VISION"></a>
</p>

# NUVMI VISION

<p align="center"><strong>Videomonitoramento inteligente em nuvem</strong></p>

<p align="center">
  <a href="README.pt-BR.md"><strong>Português (Brasil)</strong></a>
  &nbsp;·&nbsp;
  <a href="README.md">English</a>
  &nbsp;·&nbsp;
  <a href="https://nuvmi.vision/">Site oficial</a>
  &nbsp;·&nbsp;
  <a href="https://nuvmi-vision.github.io/.github/">Painel NIVS</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md">Padrão visual</a>
</p>

![Status de desenvolvimento da NUVMI Vision](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/development-status.svg)

*Cartão de status estático e versionado. Alternativa textual: fase de desenvolvimento;
progresso não aferido; status baseado em evidências; sem afirmação de prontidão para
produção.*

---

## Objetivo

**NUVMI Vision** é a plataforma de videomonitoramento inteligente da NUVMI, entregue como
serviço em nuvem. Reúne vídeo ao vivo, câmeras, gravações em nuvem e análise assistida por
IA em um único ambiente, para que a operação parta da imagem e chegue à ação.

**NUVMI OS** é o ecossistema de agentes de IA que apoia o desenvolvimento, a manutenção,
a documentação e a evolução dessa plataforma. É a camada de engenharia por trás da NUVMI
Vision: o lugar onde o conhecimento de produto é escrito, mantido atualizado e
transformado em mudanças que podem ser revisadas.

Este repositório é o **perfil institucional público** desse trabalho. As interfaces
apresentadas em [nuvmi.vision](https://nuvmi.vision/) e na
[demonstração interativa](https://nuvmi.vision/demos/sistema.html) são **ilustrativas** e
usam imagens e dados de exemplo. Nada nesta página afirma que uma dada capacidade esteja
em produção, certificada ou homologada.

---

## Cartão de status

| Medida | Valor | Denominador | Data | Evidência |
|---|---|---|---|---|
| Progresso funcional | **Não aferido** | Nenhum critério de aceite funcional definido ainda | 2026-12-05 | [Padrão visual](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) |
| Categorias de capacidade com fonte pública | **16 / 16 (100 %)** | 16 categorias definidas nesta tabela | 2026-12-05 | Tabela de capacidades abaixo |
| Superfície de navegação da demonstração | **20 entradas em 6 grupos** | 37 caminhos de interface registrados na demonstração | 2026-12-05 | [Demonstração interativa](https://nuvmi.vision/demos/sistema.html) |
| Denominador de referência da plataforma | **110 / 110 desktop · 111 / 111 mobile — cobertura não aferida** | Referência DEV aprovada, não verificada contra esta demonstração | 2026-12-05 | [Plataforma](https://nuvmi.vision/plataforma.html) |
| Repositórios públicos confirmados | **1** (`.github`, público) | API anônima da organização | 2026-12-05 | [NUVMI-Vision](https://github.com/NUVMI-Vision) |

> **Como ler a métrica.** Um percentual é `critérios comprovados / critérios definidos ×
> 100`. Sem denominador ou sem evidência, o valor permanece **Não aferido**. Um documento
> publicado não é código implementado, e uma tela de demonstração não é um serviço
> implantado. Percentuais históricos não são reutilizados como estado atual.

---

## Arquitetura em blocos

![Arquitetura lógica proposta da NUVMI Vision](https://raw.githubusercontent.com/NUVMI-Vision/.github/main/assets/architecture.svg)

*Alternativa textual: camada de experiência (web, mobile, administração) sobre um gateway
de API; abaixo, serviços de plataforma (vídeo e dispositivos, analíticos e alertas,
integrações e notificações), engines de IA e armazenamento de dados e mídia.*

**[Abrir a arquitetura interativa](https://nuvmi-vision.github.io/.github/#arquitetura)**

**Estado destes blocos: _proposto_.** O diagrama acima descreve a arquitetura lógica
pretendida. Não é uma implantação verificada e não afirma um fluxo de execução, um
backend, workers, bancos de dados ou endpoints de integração — nada disso é evidenciado
 pelas fontes disponíveis para esta publicação.

### Superfície publicada — agrupamento lógico

O Mermaid abaixo é uma **fonte técnica complementar** para os grupos lógicos do material
publicado. Agrupa o que é público; não descreve comportamento de execução.

```mermaid
graph TD
  subgraph PUB["Público — superfície publicada"]
    SITE["Site institucional<br/>nuvmi.vision"]
    DEMO["Demonstração interativa<br/>exemplos ilustrativos"]
    NIVS["Painel NIVS<br/>GitHub Pages"]
    REPO[".github<br/>este perfil público"]
  end

  subgraph STD["Público — padrões e modelos"]
    VS["VISUAL-STANDARD.md"]
    RT["README-TEMPLATE.md"]
    DOCS["docs/ — HTML interativo<br/>SVG inline"]
  end

  subgraph RESTRICTED["Privado — acesso restrito"]
    PRIV["Repositórios internos de<br/>documentação e contratos<br/>nomes e destinos<br/>não publicados aqui"]
  end

  subgraph PENDING["Não evidenciado como existente"]
    BE["Serviços de backend"]
    WK["Workers"]
    DB["Bancos de dados"]
    INT["Endpoints de integração"]
  end

  REPO --> SITE
  REPO --> DEMO
  REPO --> NIVS
  REPO --> STD
  REPO --> PRIV
  REPO -. "descreve, pendente" .-> PENDING

  classDef pending stroke-dasharray: 5 5,opacity:0.75;
  classDef restricted stroke-dasharray: 3 3,opacity:0.85;
  class BE,WK,DB,INT pending;
  class PRIV restricted;
```

Os grupos tracejados estão intencionalmente vazios de componentes confirmados. Serviços
de execução, workers em segundo plano, bancos de dados e endpoints de integração **não**
são evidenciados pelas fontes disponíveis para esta publicação, e por isso permanecem
explicitamente pendentes em vez de serem desenhados como existentes.

### Grupos de capacidade na demonstração oficial

A própria navegação da demonstração está agrupada como abaixo. É uma descrição da
estrutura de menu da interface demonstrativa — não de uma arquitetura implantada.

```mermaid
graph TD
  OP["Operação"]
  GE["Gestão"]
  AN["Analíticos"]
  PH["IA Telefônica"]
  IN["Infraestrutura"]
  AD["Administração"]

  OP --> O1["Visão geral · Mapa · Ao vivo · Gravações · Alertas · Mosaicos"]
  GE --> G1["Câmeras · Usuários e acessos · Perímetros"]
  AN --> A1["Facial · Objetos · Prevenção de perdas · OCR / LPR · Machine Learning"]
  PH --> P1["Gestão da IA"]
  IN --> I1["Armazenamento · Status do servidor"]
  AD --> D1["Revendas SaaS · Empresas SaaS · E-mail e segurança"]
```

---

## Capacidades por categoria

Toda categoria recebe um status explícito. O status descreve **onde está a evidência**,
nunca uma afirmação de implantação.

| Status | Significado |
|---|---|
| **Anunciado / demonstrado** | Apresentado no site oficial ou na demonstração interativa oficial, com dados de exemplo. |
| **Desenvolvimento documentado** | Descrito na documentação publicada desta organização. |
| **Planejado / proposto** | Identificado explicitamente como proposta ou arquitetura pretendida. |
| **Não verificado** | Nenhuma fonte pública ou autorizada foi encontrada; mantido visível e aberto. |

| # | Categoria | Capacidade | Status | Evidência |
|---|---|---|---|---|
| 1 | Vídeo ao vivo | Visualização ao vivo, mosaicos e layouts multicâmera | Anunciado / demonstrado | [Plataforma](https://nuvmi.vision/plataforma.html), [Aplicativo](https://nuvmi.vision/app), telas *Ao vivo* e *Mosaicos* |
| 2 | Câmeras | Inventário de câmeras, organização por unidade, configuração por câmera | Anunciado / demonstrado | [Como funciona](https://nuvmi.vision/como-funciona), telas *Câmeras* e *Detalhes da câmera* |
| 3 | Gravações em nuvem | Gravação em nuvem, navegação por linha do tempo, superfície de armazenamento | Anunciado / demonstrado | [Plataforma](https://nuvmi.vision/plataforma.html), telas *Gravações* e *Armazenamento* |
| 4 | Mapas | Vista de mapa com localização e situação das câmeras | Anunciado / demonstrado | [Plataforma](https://nuvmi.vision/plataforma.html), tela *Mapa* |
| 5 | IA / analíticos | Regras de detecção, áreas de interesse, configuração de regras | Anunciado / demonstrado | [Analytics](https://nuvmi.vision/solucoes/analytics.html), telas *Perímetros* e *Detalhes do perímetro* |
| 6 | OCR / LPR | Leitura de placas associada ao ponto de captura e ao horário | Anunciado / demonstrado | [LPR / OCR](https://nuvmi.vision/solucoes/lpr-ocr), entrada de menu *OCR / LPR* |
| 7 | Objetos | Detecção de objetos com câmera e horário | Anunciado / demonstrado | Entrada de menu *Objetos*, modelo de exemplo *Detecção de pessoas e objetos* |
| 8 | Machine learning | Gestão de modelos e amostras de referência | Anunciado / demonstrado | Telas *Machine learning* e *Modelo* |
| 9 | Regras de alarme | Perímetros, regras de detecção, fila de alertas e severidade | Anunciado / demonstrado | [Analytics](https://nuvmi.vision/solucoes/analytics.html), telas *Perímetros* e *Alertas* |
| 10 | Ocorrências | Registro de ocorrência com imagem, câmera, horário e status | Anunciado / demonstrado | [Como funciona](https://nuvmi.vision/como-funciona), entrada de menu *Alertas* |
| 11 | IA telefônica | Assistente conversacional, configuração e histórico de chamadas | Anunciado / demonstrado | Telas *IA telefônica*, *Configuração da assistente* e *Detalhes da chamada* |
| 12 | Relatórios / indicadores | Indicadores de utilização do servidor | Anunciado / demonstrado | Tela *Status do servidor* |
| 12 | Relatórios / indicadores | Módulo consolidado de relatórios gerenciais | **Não verificado** | Nenhuma fonte pública ou autorizada encontrada |
| 13 | Integrações / webhooks | Entrega de eventos da plataforma a outros sistemas por API | Anunciado / demonstrado | [Como funciona](https://nuvmi.vision/como-funciona) — etapa de integração |
| 13 | Integrações / webhooks | Entrega por webhook | **Não verificado** | Nenhuma fonte pública ou autorizada encontrada |
| 14 | Multi-tenant | Operação multiempresa (SaaS), empresas e rede de revendas | Anunciado / demonstrado | [Política de privacidade](https://nuvmi.vision/privacidade), entradas de menu *Empresas SaaS* e *Revendas SaaS* |
| 15 | Segurança / auditoria | Perfis de acesso, áreas restritas, e-mail e segurança, consulta audível de eventos | Anunciado / demonstrado | [Política de privacidade](https://nuvmi.vision/privacidade), [Termos de uso](https://nuvmi.vision/termos-de-uso), telas *Perfis de acesso* e *E-mail e segurança* |
| 16 | Gestão comercial / operacional | Empresas SaaS, rede de revendas, alocação de câmeras por empresa | Anunciado / demonstrado | Entradas de menu *Empresas SaaS* e *Revendas SaaS* |

### Superfície de documentação pública

| Artefato | Status | Evidência |
|---|---|---|
| Padrão visual da organização | Desenvolvimento documentado | [VISUAL-STANDARD.md](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) |
| Modelo de README | Desenvolvimento documentado | [README-TEMPLATE.md](https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md) |
| Arquitetura interativa (SVG inline) | Desenvolvimento documentado | [docs/architecture.html](https://github.com/NUVMI-Vision/.github/blob/main/docs/architecture.html) |
| Blocos da arquitetura lógica | Planejado / proposto | [architecture.svg](https://github.com/NUVMI-Vision/.github/blob/main/assets/architecture.svg) |
| Mapa do ecossistema | Planejado / proposto | [ecosystem-map.svg](https://github.com/NUVMI-Vision/.github/blob/main/assets/ecosystem-map.svg) |

> A demonstração rotula suas próprias páginas de detalhe, formulários e configurações como
> **propostas de UX aguardando revisão**, e informa que integrações reais dependem dos
> contratos de API da plataforma. Esses itens são portanto tratados aqui como
> *Planejado / proposto*, e não como funcionalidade entregue.

---

## Explore o ecossistema

Cada camada tem uma responsabilidade própria. Siga os links da tabela para explorar o
próximo conector lógico. O fluxo é conceitual; integrações de execução e disponibilidade
não são verificadas.

| Camada | O que faz | Próximo conector |
|---|---|---|
| <a name="experience"></a> Experiência | Web, mobile e administração apresentam os fluxos e as visões operacionais do usuário. | [APIs](#apis) |
| <a name="apis"></a> APIs | O gateway é a fronteira proposta para requisições e contratos de domínio; integrações conectam sistemas externos autorizados. | [Serviços](#servicos) |
| <a name="services"></a><a name="servicos"></a> Serviços | Vídeo, analíticos, alertas e notificações isolam responsabilidades de produto. | [Engines de IA](#engines) ou [Resultados](#resultados) |
| <a name="engines"></a> Engines de IA | Processamento de IA reutilizável previsto para analíticos de vídeo e domínios relacionados. | [Dados](#dados) |
| <a name="data"></a><a name="dados"></a> Dados | Organização proposta de mídia, eventos e metadados; a tecnologia real de persistência está pendente de inventário. | [Resultados](#resultados) |
| <a name="outcomes"></a><a name="resultados"></a> Resultados | Resultados retornam às interfaces autorizadas como visões operacionais, alertas, relatórios ou integrações. | [Experiência](#experience) |
| Base reutilizável | Design system, modelos e bibliotecas apoiam o desenvolvimento consistente entre componentes. | [Experiência](#experience) |
| Plataforma | Infraestrutura e automação apoiam o desenvolvimento e as operações previstas. | [Governança](#governanca) |
| <a name="governance"></a><a name="governanca"></a> Governança | A documentação registra evidências, padrões e decisões; o NUVMI OS apoia sua evolução. | [Princípios de engenharia](#principios-de-engenharia) |

---

<a name="principios-de-engenharia"></a>
## Princípios de engenharia

- Contratos de API e documentação técnica versionados.
- Isolamento entre empresas, permissões por perfil e auditabilidade.
- Privacidade desde a concepção e uso responsável dos analíticos de vídeo.
- Serviços modulares, bibliotecas reutilizáveis e experiência de usuário consistente.

---

## NUVMI OS

O NUVMI OS é o ecossistema de agentes de IA que apoia o desenvolvimento, a documentação, a
manutenção e a evolução da NUVMI Vision. É distinto do produto de videomonitoramento.

---

## Inventário de repositórios

São listados apenas os repositórios cuja existência e responsabilidade institucional
estejam autorizadas para publicação pública.

| Repositório | Categoria | Responsabilidade institucional | Tecnologia | Estado | Link |
|---|---|---|---|---|---|
| `.github` | Perfil público | Apresentação institucional da NUVMI Vision e do NUVMI OS: este README em português brasileiro e inglês, o padrão visual público, o modelo de README e a documentação interativa | Markdown, Git, SVG, HTML, Mermaid | Público | [NUVMI-Vision/.github](https://github.com/NUVMI-Vision/.github) |

A organização também mantém **repositórios privados** para documentação interna e para
contratos de plataforma. O **acesso é restrito por autorização**, e seus nomes,
destinos, conteúdos e estado são deliberadamente **não publicados aqui**. Rotas internas,
hosts, endpoints, identificadores e credenciais estão fora do escopo de um perfil
público.

> Um `404` anônimo para um repositório privado é indistinguível de um repositório que não
> existe. Nada nesta página afirma qualquer um dos dois casos.

---

## Status operacional e bloqueios

| Item | Estado | Evidência |
|---|---|---|
| Perfil público publicado | Publicado | [NUVMI-Vision/.github](https://github.com/NUVMI-Vision/.github), branch `main` |
| Documentação interativa hospedada | Publicado | [nuvmi-vision.github.io/.github](https://nuvmi-vision.github.io/.github/) |
| Execução funcional e disponibilidade | **Não aferido** | Sem critérios de aceite e sem evidência de execução autorizada |
| Inventário de repositórios privados | **Restrito** | Somente acesso autorizado |
| Backend, workers, bancos de dados, endpoints de integração | **Pendente** | Não evidenciado por nenhuma fonte disponível para esta publicação |

---

## Próximo passo

**Estabelecer os critérios de aceite funcionais e seu denominador**, para que o
*Progresso funcional* passe de *Não aferido* para um valor medido com evidência — sem
alterar o significado dos percentuais publicados.

---

## Recursos

| Recurso | Descrição | Disponibilidade |
|---|---|---|
| [nuvmi.vision](https://nuvmi.vision/) | Site institucional | Público |
| [Plataforma](https://nuvmi.vision/plataforma.html) | Visão geral da plataforma | Público |
| [Como funciona](https://nuvmi.vision/como-funciona) | Da câmera ao alerta | Público |
| [Demonstração interativa](https://nuvmi.vision/demos/sistema.html) | Interface ilustrativa com dados de exemplo | Público |
| [Painel NIVS](https://nuvmi-vision.github.io/.github/) | Navegação visual interativa | Público |
| [Aplicativo](https://nuvmi.vision/app) | Acesso móvel | Público |
| [Política de privacidade](https://nuvmi.vision/privacidade) | Tratamento de dados, papéis sob a LGPD, dados biométricos | Público |
| [Termos de uso](https://nuvmi.vision/termos-de-uso) | Escopo de uso, responsabilidades e limitações | Público |
| [Padrão visual](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md) | Padrão visual da organização | Público |
| [Modelo de README](https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md) | Estrutura de referência para READMEs de componente | Público |

---

## Notas

- Este README descreve **capacidades e suas evidências**, não um sistema em execução. Não
  afirma execução funcional, certificação, homologação ou implantação em produção.
- Os dados de demonstração — nomes de câmeras, placas, rostos, eventos e métricas — são
  fictícios. Nenhuma imagem, registro biométrico, placa ou nome pessoal real é publicado
  aqui.
- Nenhuma credencial, token, host interno, endpoint interno, dado pessoal ou conteúdo de
  repositório privado é publicado aqui.
- Os recursos de marca são referenciados a partir do site oficial e não são redesenhados
  nem alterados.
- Esta página segue o [padrão visual oficial](https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md):
  SVG estático versionado, sem JavaScript, sem serviços externos de badges e com
  alternativa textual para cada gráfico.

---

<p align="center"><sub>© 2026 NUVMI Vision · <a href="https://nuvmi.vision/">nuvmi.vision</a></sub></p>

<p align="center"><sub><a href="https://github.com/NUVMI-Vision/.github/blob/main/VISUAL-STANDARD.md">Padrão visual / Visual documentation standard</a> · <a href="https://github.com/NUVMI-Vision/.github/blob/main/README-TEMPLATE.md">README template</a></sub></p>
