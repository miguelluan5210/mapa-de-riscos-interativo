# Funcionalidades

[← Voltar ao README](../README.md)

## Tela principal (scrApp)

Menu lateral no computador e abas embaixo no celular.

**Mapas**
- Indicadores pra editor e admin: mapas com versão vigente, aguardando aprovação (com a idade da mais antiga), em rascunho, sem planta e vigentes há mais de 1 ano. Clicar num indicador filtra a lista.
- Filtro de versões **Ativos / Inativos / Todos**, com busca.
- Cards com miniatura (planta + pontos coloridos), selo da revisão (ex.: "Rev 02 · vigente"), situação, código, setor, desenho e datas.
- Ao tocar num mapa, editor e admin veem as ações: alterar o último mapa, criar do zero, revisar envio pendente, ver, imprimir e dados do mapa. Quem é consulta abre o mapa direto.
- **Novo mapa de risco:** escolhe um mapa cadastrado (planta) e começa o desenho em branco.

**Aprovações** (admin): revisões pendentes.

**Histórico:** revisões e decisões. Quem é consulta vê só as aprovadas.

**Cadastros** (admin): mapas (planta, orientação, ativo/inativo, exclusão definitiva), agentes, grupos (cor da legenda), recomendações e acessos.

## Editor (scrEditor)

| Modo | Uso |
|---|---|
| VER | Versão vigente |
| EDITAR | Rascunho |
| REVISAR | Admin compara a revisão enviada com a vigente: itens novos, alterados e removidos |
| HIST | Revisão antiga, só leitura, mostrando se é vigente ou histórica |

- **Ferramentas:** Selecionar, + Ponto, + Texto, Mover e Excluir.
- **Ajuste fino** com setas, em passo Fino, Normal ou Rápido.
- **Zoom** de 100 a 400%, com pan.
- **Propriedades do ponto:** agentes (um ponto pode ter vários, e o círculo fica dividido nas cores dos grupos), grau P/M/G (tamanho do círculo), lado do rótulo, número do círculo, texto e tamanho da fonte.
- No computador o painel de propriedades fica na lateral; no celular vira uma folha que sobe de baixo.
- **Ações do fluxo:** enviar pra aprovação, aprovar, reprovar, retirar envio, descartar alterações e imprimir.

## Impressão (scrImprimir)

- Tela fixa de 1123 × 794 px, que é um A4 deitado.
- **Cabeçalho:** área, código, setor, desenho, revisão, situação e selo da CIPA.
- **Corpo:** mapa grande, legenda dos grupos com a quantidade de pontos e o grau, e as recomendações.
- **Rodapé:** elaborado por, aprovado por (com as datas) e data da impressão.
- Se a versão impressa não é a vigente, aparece um selo vermelho: "RASCUNHO · sem validade" ou "VERSÃO HISTÓRICA".

## Regras gerais

- Enviar exige descrição e bloqueia se algum ponto estiver sem agente.
- Reprovar exige motivo.
- Criar do zero desativa os itens do rascunho e não apaga nenhuma revisão.
- Inativar um mapa guarda tudo. A exclusão definitiva é só pro admin e pede o código do mapa digitado.
- Uma gravação nova não começa enquanto outra está em andamento.
