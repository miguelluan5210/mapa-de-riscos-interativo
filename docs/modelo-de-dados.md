# Modelo de dados

[← Voltar ao README](../README.md)

Cinco listas do SharePoint. O código do mapa (`MR-001`, `MR-002`…) é a chave usada no app todo.

## lstMapas: um registro por mapa (área)

| Coluna | Para que serve |
|---|---|
| `Title` | Código do mapa |
| `NomeArea`, `Setor`, `NumDesenho` | Identificação |
| `Planta` | Coluna de imagem com a planta baixa limpa |
| `LarguraPx`, `AlturaPx` | Só a proporção (paisagem 1414×1000, retrato 1000×1414) |
| `StatusMapa` | RASCUNHO / EM_APROVACAO / PUBLICADO |
| `RevPublicada` | Ponteiro pra revisão vigente |
| `DataPublicacao` | Quando a vigente foi publicada |
| `Ativo` | Inativo sai da lista, mas mantém tudo |

## lstItens: rascunho editável

| Coluna | Para que serve |
|---|---|
| `Title` | `P-xxxxxx` (ponto) ou `T-xxxxxx` (texto) |
| `CodMapa` | Mapa a que pertence |
| `TipoItem` | PONTO / TEXTO |
| `PosX`, `PosY` | Posição relativa à planta, de 0 a 1 |
| `Grau` | P / M / G |
| `Agentes` | `GRUPO\|Agente;GRUPO\|Agente` |
| `Texto`, `TamanhoFonte` | Rótulo de texto |
| `LadoLegenda` | Lado do rótulo do ponto |
| `NumCirculo` | Número do círculo |
| `Ativo` | Excluir = `Ativo: false` |

## lstRevisoes: cada envio, congelado

| Coluna | Para que serve |
|---|---|
| `Title`, `CodMapa`, `NumRev` | Identificação (`MR-001-R01`) |
| `Descricao` | O que mudou (obrigatória no envio) |
| `EnviadoMatricula`, `EnviadoNome`, `DataEnvio` | Quem enviou |
| `StatusRev` | PENDENTE / APROVADA / REPROVADA / CANCELADA |
| `DecididoMatricula`, `DecididoNome`, `DataDecisao`, `Comentario` | Quem decidiu e o motivo |
| `Snapshot` | JSON com todos os itens no momento do envio |

## lstCadastros: tabelas de apoio numa lista só

O tipo do cadastro fica em `TipoCad`:

- **GRUPO:** código, nome na legenda e cor
- **AGENTE:** nome e grupo
- **RECOMENDACAO:** texto que sai na impressão
- **PARAMETRO:** por exemplo, `AUTOAPROVACAO`

## lstUsuariosApps

Lista única de usuários, a mesma dos outros apps: a pessoa é cadastrada uma vez só e o perfil vale pra todos.

| Coluna | Para que serve |
|---|---|
| `Title`, `Email`, `Matricula` | Quem é. O e-mail é o mesmo do login |
| `Perfil` | ADMIN, LANCADOR ou CONSULTA, igual em todos os apps |
| `Gerência` | Usada pelo app de estoque |
| `Salas` | Salas da pessoa (`0` = todas, ou `2;4`) |
| `Ativo` | Inativo perde a permissão |
| `AreasRisco` | Áreas que a pessoa edita neste app (`*` ou `MR-001;MR-002`) |

## Dados de exemplo

Em [`examples/dados_ficticios`](../examples/dados_ficticios) tem CSVs inventados no formato dessas listas. Os grupos seguem a convenção usual de cores de mapa de risco (físico, químico, biológico, ergonômico e acidente). Em `lstCadastros`, os nomes das colunas e os valores de `LadoLegenda` são ilustrativos.
