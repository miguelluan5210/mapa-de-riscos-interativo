# Desenvolvimento e decisões técnicas

[← Voltar ao README](../README.md)

Aqui estão os problemas que apareceram durante o desenvolvimento e como resolvi cada um. Os trechos de código são curtos e adaptados: o código completo do app não é publicado.

## Problemas e soluções

| Problema | Como ficou |
|---|---|
| O canvas não informa o X/Y do clique numa imagem | Grade de botões transparentes sobre a parte visível da planta, feita com uma galeria de linhas dentro de uma galeria de colunas. As células são menores no computador e maiores no toque, e o ponto cai no centro da célula. O zoom aumenta a precisão |
| Não existe arrastar nem evento de teclado no canvas | Mover = selecionar e tocar no destino. As setas ganharam passo Fino, Normal e Rápido. Arrastar de verdade só com componente PCF, que preferi não usar |
| O ponto às vezes não aparecia no primeiro clique | O ponto só aparecia depois da resposta do SharePoint (~1 s). Passei a mostrar na hora (inserção otimista) e troquei a galeria única de centenas de botões por galerias aninhadas, cada uma com poucos itens |
| Setas lentas | Cada toque gravava no SharePoint e travava a próxima seta. Agora o ponto move só na tela e o app grava uma vez, 0,7 s depois do último toque |
| Duas versões "ativas" ao mesmo tempo | O status ativo/inativo é derivado do ponteiro `RevPublicada`, sem coluna nova. Como o SharePoint não tem transação, duas gravações poderiam deixar o histórico inconsistente |
| PDF saía errado (botões vazando, mapa pequeno, legenda sem cor) | Tela própria de A4. O navegador não imprime cor de fundo, então tudo que tem cor (pontos, legenda, linhas) é desenhado em SVG |
| Mapa novo abriu com pontos de um mapa antigo | O mapa antigo tinha sido apagado direto no SharePoint, e o código foi reaproveitado. Agora o código nunca repete e existe exclusão completa pelo app |
| Gravar a imagem da planta | A coluna de imagem do SharePoint espera um registro. Gravo pelo `.Image` de um controle Image, não pelo `.Media` do AddMedia |
| Divisão por zero no Studio | A miniatura dividia pela proporção de um mapa ainda não escolhido. Agora usa uma proporção padrão |

## Sincronização por assinatura

Pra não piscar a tela a cada 30 s, o timer lê as listas numa coleção separada e só troca a coleção da tela se a assinatura mudar:

```powerfx
If(
    Concat(colSyncMapas, ID & ":" & Text(Modificado, "yyyymmddhhmmss"), ",") <>
    Concat(colMapas,     ID & ":" & Text(Modificado, "yyyymmddhhmmss"), ","),
    ClearCollect(colMapas, colSyncMapas)
)
```

## Pontos desenhados em SVG

Cada ponto vira um trecho de SVG montado em texto, com a posição relativa (0 a 1) convertida pro tamanho da área de desenho:

```powerfx
"<circle cx='" & Text(PosX * Largura, "0.0", "en-US") &
"' cy='" & Text(PosY * Altura, "0.0", "en-US") &
"' r='" & raio & "' fill='" & corGrupo & "'/>"
```

Uso o `"en-US"` no `Text()` pra garantir o ponto como separador decimal no SVG, seja qual for o idioma do dispositivo. Quando o ponto tem agentes de mais de um grupo, o círculo é dividido em fatias, uma por cor.

## O que eu faria em seguida

- Versionar a planta, com uma coluna de imagem em `lstRevisoes`.
- Travar a numeração de mapas novos. Hoje o app confere antes de gravar, mas dois admins cadastrando no mesmo segundo ainda podem pegar o mesmo número.
