# src/ — código anonimizado

Aqui está o código do projeto, tirado direto dos arquivos que uso no trabalho. Troquei por valores genéricos tudo que identifica a empresa: endereços do SharePoint, servidores, bancos, nomes de tabelas, listas e views, e-mails, IDs de listas e conexões, códigos de sala, numeração dos fornos e nomes de fornecedores. A lógica está igual à original.

## Por onde começar

- `powerapps/App.pa.yaml`: `nfSvgUri` e as fórmulas que montam o mapa como SVG em cima da planta
- `powerapps/scrEditor.pa.yaml`: o editor onde os pontos de risco são desenhados e movidos
- `powerapps/scrImprimir.pa.yaml`: a montagem da folha A4 pra impressão
- `powerapps/App.pa.yaml`: perfis (`nfAdmin`, `nfEditor`) e o fluxo de revisão e aprovação

## powerapps/

Telas do app em Power Fx (.pa.yaml).

- `App.pa.yaml`: configuração geral, paleta, perfis e fórmulas do desenho em SVG
- `scrApp.pa.yaml`: lista de mapas, revisões e aprovações
- `scrEditor.pa.yaml`: editor do mapa
- `scrImprimir.pa.yaml`: impressão em A4

O código não roda sozinho: depende das listas, do banco e das conexões da empresa, que não estão aqui.
