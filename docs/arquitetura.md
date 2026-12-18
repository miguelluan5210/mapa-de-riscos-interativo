# Arquitetura

[← Voltar ao README](../README.md)

## Peças

| Peça | Papel |
|---|---|
| Power Apps (canvas) | O app inteiro: edição, fluxo de aprovação, gestão e impressão |
| SharePoint: 5 listas | `lstMapas`, `lstItens`, `lstRevisoes`, `lstCadastros`, `lstUsuariosApps` |
| Base de funcionários ativos | Identifica o usuário (e-mail → matrícula e nome) |
| SVG em Power Fx | Desenho dos pontos, setas, rótulos, miniaturas e legenda |
| Print() do navegador | Gera o PDF A4 a partir da tela de impressão |

## Telas

```mermaid
flowchart LR
    APP[scrApp<br/>Mapas · Aprovações<br/>Histórico · Cadastros] -->|abrir mapa| ED[scrEditor<br/>VER · EDITAR<br/>REVISAR · HIST]
    APP -->|imprimir| PR[scrImprimir<br/>A4 1123 × 794]
    ED -->|imprimir| PR
    ED -->|voltar| APP
```

## Rascunho, revisão e versão vigente

- `lstItens` é **o rascunho**. Editar mexe só ali.
- Enviar pra aprovação **congela** o rascunho num snapshot JSON dentro de uma linha de `lstRevisoes`.
- `lstMapas.RevPublicada` aponta pra revisão vigente. A versão vigente é a revisão APROVADA com `NumRev = RevPublicada`, e as outras aprovadas são históricas.
- Descartar alterações reconstrói o rascunho a partir do snapshot da versão vigente.

```mermaid
sequenceDiagram
    autonumber
    participant E as Editor
    participant App as Power Apps
    participant SP as SharePoint
    participant A as Admin

    E->>App: edita pontos e textos
    App->>SP: grava em lstItens (rascunho)
    E->>App: enviar (descrição)
    App->>SP: lstRevisoes: snapshot JSON, PENDENTE
    App->>SP: lstMapas: EM_APROVACAO (edição trava)
    A->>App: aprovar
    App->>SP: relê revisão e mapa (pendente e mais nova?)
    App->>SP: revisão → APROVADA
    App->>SP: mapa → RevPublicada = nova revisão
    alt segunda gravação falha
        App->>SP: revisão volta pra PENDENTE
    end
```

## Perfis e acesso

- O usuário é reconhecido pelo e-mail na base de funcionários ativos.
- `lstUsuariosApps`, a mesma lista dos outros apps, define o perfil: ADMIN é **Admin** e LANCADOR é **Editor**. A coluna `AreasRisco` diz quais áreas o editor pode alterar (`*` ou uma lista de códigos).
- Quem tem o perfil CONSULTA ou não está na lista é **Consulta**: vê e imprime só a versão vigente, e no histórico vê só as revisões aprovadas.
- Auto-aprovação: por padrão quem enviou pode aprovar. Com o parâmetro `AUTOAPROVACAO = NAO` em `lstCadastros`, passa a exigir outra pessoa.

## Sincronização

- Um timer de 30 s relê as listas em coleções separadas (`colSync*`).
- Ele compara uma assinatura feita com `ID:Modificado` de cada registro e só troca a coleção da tela se algo mudou.
- Não roda durante gravação, com janela aberta ou com ferramenta ativa.
- No editor, se outra pessoa enviar, aprovar ou mexer no rascunho do mesmo mapa, a tela recarrega e avisa.
