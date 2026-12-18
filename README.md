# Mapa de Riscos Interativo · Power Apps

App em **Power Apps + SharePoint** pra criar, revisar, aprovar e imprimir os mapas de risco das áreas. Os pontos de risco são desenhados direto sobre a planta baixa, sem depender do CAD da engenharia.

> Versão de portfólio. O app foi desenvolvido e testado em ambiente de testes, com mapas de teste. Nomes, endereços e fontes de dados foram trocados ou removidos, e os dados de exemplo são fictícios. As imagens são dos mapas de teste, com a marca da empresa e nomes de área borrados.

**In English:** Power Apps + SharePoint app to create, review, approve and print area risk maps. Risk points are drawn directly on the floor plan, with SVG built in Power Fx, so no CAD is needed. Built and tested in a test environment. Portfolio version: names, data sources and data were replaced or removed.

![Editor do mapa](assets/screenshots/01-editor.png)


## O desafio técnico

O canvas do Power Apps não informa onde o usuário clicou numa imagem e não tem arrastar. Pra desenhar sobre a planta, montei uma grade de botões transparentes com galerias aninhadas, guardei as posições relativas à planta (0 a 1) e desenhei pontos, legenda e miniaturas em SVG montado no Power Fx. O SVG também resolveu a impressão, porque o navegador não imprime cor de fundo de controle.

---

## Sumário

- [O problema](#o-problema)
- [A solução](#a-solução)
- [Como funciona na prática](#como-funciona-na-prática)
- [Arquitetura](#arquitetura)
- [Decisões técnicas](#decisões-técnicas)
- [Tecnologias](#tecnologias)
- [Limitações conhecidas](#limitações-conhecidas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Autor](#autor)

---

## O problema

O mapa de risco de cada área era desenhado em CAD pela engenharia. Qualquer mudança, como um ponto novo, um agente trocado ou um layout alterado, entrava na fila da engenharia e levava **cerca de 3 meses** pra sair. Nesse meio tempo, o mapa afixado na área ficava desatualizado.

## A solução

Separei o mapa em duas partes:

- **a planta baixa**, que entra uma vez como imagem limpa, sem os riscos;
- **os riscos**, que viram dados (posição, agentes, grau e texto) e são desenhados pelo app por cima da planta.

Assim, quem conhece a área faz a alteração no app, ela passa por aprovação e sai pronta pra imprimir em A4.

## Como funciona na prática

1. O usuário é reconhecido pelo e-mail corporativo e recebe um perfil:

   | Perfil | O que faz |
   |---|---|
   | **Admin** | Cadastra mapas, plantas, agentes, grupos, recomendações e acessos. Aprova ou reprova revisões |
   | **Editor** | Edita o rascunho das áreas liberadas pra ele e envia pra aprovação |
   | **Consulta** | Qualquer funcionário ativo. Vê e imprime só a versão vigente |

2. Na tela principal aparecem os mapas em cards com miniatura, revisão e situação, além de indicadores pra quem edita (aguardando aprovação, em rascunho, sem planta, vigente há mais de 1 ano).
3. O editor abre o mapa, coloca pontos e textos sobre a planta, escolhe agentes e grau e envia pra aprovação com uma descrição.
4. O admin compara a revisão enviada com a vigente (itens novos, alterados e removidos) e aprova ou reprova.
5. Qualquer pessoa imprime a versão vigente numa folha A4 com legenda, recomendações e assinaturas.

Detalhes de cada tela em [`docs/funcionalidades.md`](docs/funcionalidades.md).

| Tela principal | No celular |
|---|---|
| ![Tela principal](assets/screenshots/02-tela-principal.png) | ![Celular](assets/screenshots/03-celular.png) |

## Arquitetura

```mermaid
flowchart LR
    U([Admin · Editor · Consulta]) --> APP[Power Apps canvas<br/>3 telas]
    APP <-->|Patch · leitura| SP[(SharePoint<br/>5 listas)]
    APP -.->|e-mail → matrícula| FUNC[(Base de funcionários<br/>ativos)]
    APP -->|SVG montado em Power Fx| DRAW[Planta + pontos<br/>+ legenda]
    DRAW --> PRINT[Tela A4<br/>Print do navegador]
    T((timer 30 s)) -.->|relê e compara| SP
```

```mermaid
stateDiagram-v2
    [*] --> Rascunho
    Rascunho --> EmAprovacao: enviar (descrição obrigatória)
    EmAprovacao --> Publicado: aprovar
    EmAprovacao --> Rascunho: reprovar (motivo obrigatório)
    EmAprovacao --> Rascunho: retirar envio
    Publicado --> Rascunho: primeira edição
    note right of Publicado
        a versão vigente continua valendo
        enquanto o rascunho é editado
    end note
```

Não usei Power Automate nem Power BI nesta versão: o fluxo de aprovação e a impressão rodam dentro do app. Mais em [`docs/arquitetura.md`](docs/arquitetura.md).

## Decisões técnicas

**1. Posição relativa à planta.** Cada ponto guarda `PosX` e `PosY` de 0 a 1, e não em pixels. O mesmo dado serve pro editor em qualquer zoom, pra miniatura do card e pra folha A4.

**2. Clique sobre a imagem com uma grade de botões.** O canvas do Power Apps não informa o X/Y do clique numa imagem. Resolvi com uma grade de botões transparentes sobre a parte visível da planta, feita com galerias aninhadas (linhas × colunas, com células menores no computador e maiores no toque). O ponto cai no centro da célula, e o zoom aumenta a precisão.

**3. Desenho em SVG montado no Power Fx.** Os pontos (com o círculo dividido nas cores dos grupos quando têm mais de um agente), as setas, os rótulos, as miniaturas e a legenda são montados como SVG em texto. Isso resolveu a impressão: o navegador não imprime cor de fundo de controle, mas imprime SVG.

**4. Versão vigente por ponteiro.** O SharePoint não tem transação. Se cada revisão tivesse uma coluna "ativa", duas gravações poderiam deixar duas versões ativas, ou nenhuma. Por isso, o mapa guarda só um ponteiro (`RevPublicada`), e trocar a versão vigente é uma gravação só. Cada revisão também guarda um **snapshot JSON** dos itens, então ver uma versão antiga usa o mesmo desenho do rascunho.

**5. Aprovação com conferência e desfazer.** Antes de aprovar, o app relê a revisão e o mapa: a revisão precisa estar pendente e ser mais nova que a vigente. Primeiro marca a revisão como aprovada, depois move o ponteiro. Se a segunda gravação falhar, a revisão volta pra pendente.

**6. Sincronização sem piscar a tela.** Um timer de 30 s lê as listas em coleções separadas e compara uma assinatura `ID:Modificado`. A tela só é atualizada se algum registro mudou. O timer não roda durante gravação, com janela aberta ou com ferramenta ativa. Se outra pessoa mexer no mesmo mapa, o editor recarrega e avisa.

**7. Edição que responde na hora.** Ponto e texto novos aparecem antes da resposta do SharePoint (inserção otimista); se a gravação for recusada, o item sai da tela e o app avisa. As setas de ajuste fino movem o ponto só na tela, e o app grava uma vez, 0,7 s depois do último toque. Antes, cada toque gravava no SharePoint e travava as setas.

**8. Código de mapa nunca reaproveitado.** O código novo é o maior já usado em mapas, revisões **e** itens, mais 1. Essa regra surgiu de um bug: um mapa apagado direto no SharePoint teve o código reaproveitado, e o mapa novo abriu com os pontos do antigo. Também criei a exclusão completa pelo app, que apaga itens, revisões e mapa, conferindo cada etapa.

Mais detalhes em [`docs/desenvolvimento.md`](docs/desenvolvimento.md).

## Tecnologias

| Ferramenta | Como usei |
|---|---|
| **Power Apps** (canvas) | 3 telas (principal, editor e impressão A4), cerca de 108 fórmulas nomeadas, layout pra computador e celular |
| **Power Fx** | geração de SVG, `JSON`/`ParseJSON` pros snapshots, `IfError` em todas as gravações, coleções de sincronização |
| **SharePoint Online** | 5 listas (mapas, itens, revisões, cadastros e usuários) e coluna de imagem pra planta |

## Limitações conhecidas

- O Power Apps canvas não tem arrastar-e-soltar nem posição exata do clique. Mover um ponto é selecionar e tocar no destino.
- A impressão funciona só no computador e sai em uma página.
- A planta não é versionada: se a imagem for trocada, as revisões antigas passam a aparecer sobre a planta nova.
- Na edição simultânea do mesmo ponto, vale a última gravação. O outro usuário vê a mudança em até 30 s.
- Ainda falta testar de ponta a ponta o desempenho da grade de toque no celular e a escala real da impressão.

## Estrutura do repositório

```
├── README.md
├── src/                      código anonimizado (veja src/README.md)
│   └── powerapps/            telas do app em Power Fx (.pa.yaml)
├── assets/screenshots/       telas do app (mapas de teste, borradas)
├── docs/
│   ├── arquitetura.md        telas, listas, perfis e sincronização
│   ├── funcionalidades.md    o que cada tela faz
│   ├── desenvolvimento.md    decisões técnicas e problemas resolvidos
│   └── modelo-de-dados.md    listas e colunas
└── examples/
    └── dados_ficticios/      CSVs fictícios no formato das listas
```

O app exportado não está aqui, porque pertence à empresa. O código em `src/` foi tirado dele, com conexões, endereços, e-mails e nomes trocados por valores genéricos.

## Autor

**Miguel Santos.** Estudante de Química Industrial e estagiário de Engenharia de Processos na indústria. Trabalho entre processo e dados, com Power Platform, Power BI e SQL.

Fiz este app do zero: a ideia de separar planta e riscos, o modelo de dados, o fluxo de revisão e a interface.

[LinkedIn](https://www.linkedin.com/in/miguellsantos) · [GitHub](https://github.com/miguelluan5210)
