# NUVMI Vision — padrão visual oficial / Visual standard

Aplicável a todos os repositórios, documentação, relatórios, diagramas e atualizações de status da organização.

## Identidade
- Fundo dos painéis #171b23; borda #394250; texto #f4f6fb.
- Verde #22c55e: comprovado/concluído; azul #4d82ec: desenvolvimento; amarelo #eab83f: pendência; vermelho #ef5350: bloqueio; cinza #64748b: não aferido.
- Usar SVG estático versionado para cartões, anéis e barras; SVG original como prévia e SVG inline em HTML com links individuais para arquitetura e fluxos principais; Mermaid apenas como fonte técnica complementar; Markdown para tabelas e links. Não depender de JavaScript, serviços externos de badges ou plugins.
- Todo gráfico deve ter alternativa textual. Não usar apenas cor para comunicar status.

## Estrutura mínima
1. Título, objetivo e cartão de status.
2. Arquitetura em blocos, com indicação explícita de proposta ou implementação.
3. Progresso por capacidade, com denominador, data e evidência.
4. Status operacional e bloqueios.
5. Próximo passo único.

## Métricas
Percentual = critérios comprovados / critérios definidos × 100. Não confundir documentação publicada com código implementado ou autonomia operacional. Se não houver denominador ou evidência, mostrar “Não aferido”. Não reutilizar percentuais históricos como estado atual.

## Governança
Preservar conteúdo existente, contratos e links. Manter documentação junto das mudanças; usar develop e revisão conforme as regras existentes. Não publicar dados privados no perfil público. A etapa atual é desenvolvimento; não declarar homologação ou produção. Atualizar SVG e tabela em conjunto, sem prometer sincronização automática.

## Template
[Modelo de README](README-TEMPLATE.md)

## Arquitetura visual obrigatória
Cada README deve preservar o desenho SVG original e oferecer uma versão HTML com SVG inline, mantendo exatamente cores, dimensões, blocos e setas. Cada bloco navegável deve usar um elemento SVG <a href> com destino autorizado, foco por teclado e destaque visual. Não substituir o desenho por tabelas HTML. O README exibe a prévia estática; o HTML deve ser aberto como documento local ou em hospedagem autorizada. Não publicar links privados em páginas públicas. Não declarar hospedagem ou validação visual sem evidência. Não exigir JavaScript. Este é o padrão principal para todos os projetos NUVMI.
