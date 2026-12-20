# Dicionario de dados (`data/raw/`)

> Dados **ficticios** (empresa Agro Santa Aurora), exceto `precos_diesel_anp.csv` (ANP, publico).
> Todas as colunas dos CSV chegam como **texto**: o tipo certo (data, numero) e responsabilidade da transformacao no Power Query.

## Convencao dos arquivos (padrao "export de ERP brasileiro")

| Item | Regra |
|---|---|
| Separador de colunas | ponto e virgula `;` |
| Decimal | virgula (`1234,56`), sem separador de milhar (exceto nos erros injetados) |
| Datas | `dd/MM/aaaa` (exceto nos erros injetados) |
| Codificacao | UTF-8, quebra de linha CRLF |
| Chaves | codigos em texto (`FZ01-T03`, `1.02.001`) |
| Safra | **nao existe coluna de safra** nos lancamentos nem nos apontamentos: o ano-safra (set a ago) e derivado da data no modelo (`dCalendario`) |

Relacionamentos pensados para o modelo estrela (F2): fatos `fRealizado`, `fOrcado`, `fOperacoes`, `fInsumos`, `fProducao`; dimensoes
`dCalendario`, `dConta`, `dCentroCusto`, `dTalhao`, `dCultura`, `dAtividade`, `dInsumo`.

## Cadastros

### `cadastro_fazendas.csv` (3 linhas) -> dimensao de fazenda (parte de `dCentroCusto`/`dTalhao`)
| Coluna | Descricao |
|---|---|
| cod_fazenda | Chave (`FZ01`..`FZ03`) |
| nome_fazenda | Nome ficticio |
| municipio, uf | Municipio de MT (cenario) |
| area_total_ha | Area total da fazenda (soma dos talhoes) |

### `cadastro_talhoes.csv` (40 linhas) -> `dTalhao`
| Coluna | Descricao |
|---|---|
| cod_talhao | Chave (`FZ01-T01`) |
| cod_fazenda | FK para fazendas |
| area_ha | Area do talhao (ha) |
| regime_posse | `Propria` ou `Arrendada` |
| tipo_solo | `Argiloso`, `Textura media`, `Arenoso` |
| tem_milho_2a_safra | `S` se recebe milho depois da soja |
| aplicacao_aerea | `S` se fungicida/inseticida tardio e feito por aviao |
| colheita_terceirizada | `S` se a colheita e feita por terceiro |

### `cadastro_culturas.csv` -> `dCultura`
`cod_cultura` (`SOJ`, `MIL`), `descricao`, `ciclo` (1a ou 2a safra), `unidade_producao` (`sc 60 kg`).

### `cadastro_centros_custo.csv` (10 linhas) -> `dCentroCusto`
| Coluna | Descricao |
|---|---|
| cod_cc | Chave: `FZxx-SOJ`, `FZxx-MIL` (produtivos), `FZxx-FRT` (frota e oficina, indireto), `ADM-CEN` (administracao central) |
| descricao | Nome |
| cod_fazenda | FZ (vazio em `ADM-CEN`) |
| cod_cultura | Cultura do centro produtivo (vazio em FRT e ADM) |
| tipo_cc | `Produtivo`, `Indireto (frota)`, `Administrativo` |
| criterio_rateio | Base de rateio prevista para a F4 (`Area cultivada por cultura`, `Area total das fazendas`) |

### `cadastro_atividades.csv` (9 linhas) -> `dAtividade`
`cod_atividade` (`CAL`, `DES`, `PLA`, `COB`, `HRB`, `MIC`, `FUN`, `INS`, `COL`), `descricao`, `grupo` (`Preparo`, `Plantio`, `Tratos`, `Colheita`).

### `cadastro_insumos.csv` (18 linhas) -> `dInsumo`
`cod_insumo` (`INS001`..), `descricao`, `categoria` (`Sementes`, `Fertilizantes`, `Corretivos`, `Defensivos`), `unidade` (`kg`, `l`, `t`, `saco`, `dose`), `cod_conta` (conta contabil do insumo).

### `plano_contas.csv` (hierarquia de 3 niveis: 18 sinteticas, 37 analiticas ativas e 3 analiticas legadas inativas = 58 linhas) -> `dConta`
| Coluna | Descricao |
|---|---|
| cod_conta | Chave: `1`, `1.01`, `1.01.001` |
| descricao | Nome da conta |
| cod_conta_pai | Conta do nivel acima (vazio no nivel 1) |
| nivel | 1, 2 ou 3 |
| grupo | `Tecnicas` (1.*), `Operacionais` (2.*), `Administrativas` (3.*) |
| tipo_conta | `Sintetica` (agrupa) ou `Analitica` (recebe lancamento) |
| ativo | `S` ou `N` |
| data_inativacao | Data em que a conta foi desativada (so as 3 contas legadas: 31/12/2023) |
| tipo_custo | `Direto`, `Indireto (rateio)` (frota/oficina) ou `Administrativo` |
| criterio_rateio | Base de rateio da F4 (vazio para custo direto) |

## Orcamento

### `orcamento.xlsx` -> `fOrcado`
Uma aba por safra, **nome sem barra**: `2024-25`, `2025-26`, `2026-27`. Layout de planilha de planejamento, de proposito **nao normalizado**:

- linhas 1 e 2: titulo e aviso; linha 3 vazia; **linha 4 = cabecalho**; dados a partir da linha 5;
- colunas: `Conta`, `Descricao da conta`, `Centro de custo`, 12 meses (`set/24` ... `ago/25`, texto), `Total safra`;
- **ultima linha = `TOTAL`**; a coluna `Total safra` e a linha TOTAL sao valores fixos, nao formulas (devem ser removidos antes de somar);
- celula vazia = sem orcamento naquele mes. Valores em R$.
- Transformacao esperada: promover cabecalho na linha 4, remover linha `TOTAL` e coluna `Total safra`, despivotar meses, converter `set/24` em data.

### `orcamento_premissas.csv`
Premissas por safra e cultura que originam o orcado de insumos e servicos.
| Coluna | Descricao |
|---|---|
| safra | `2024/25` etc. |
| cod_cultura | `SOJ`/`MIL` |
| cod_item | Insumo (`INS...`), `DIESEL`, `PRODUTIVIDADE` ou tarifa (`SRV-AEREA`, `SRV-COLHEITA-TERC`, `SRV-FRETE`, `SRV-SECAGEM`) |
| descricao, categoria, unidade | Texto |
| quantidade_por_ha | Dose por ha (soma de todas as aplicacoes da safra); litros/ha no diesel; sc/ha na produtividade; 1 nas tarifas |
| preco_unitario | R$ por unidade orcada (R$/l no diesel) |

## Realizado

### `lancamentos_realizados.csv` (~8.900 linhas, **com erros injetados**) -> `fRealizado`
| Coluna | Descricao |
|---|---|
| id_lancamento | Chave do lancamento (`L000001`); aparece repetida nas duplicidades exatas |
| data_lancamento | Data (texto; ver erros) |
| cod_conta | FK para o plano de contas (analitica) |
| cod_cc | FK para centros de custo |
| historico | Texto livre do lancamento |
| fornecedor | Nome do fornecedor (ficticio) ou `Folha de pagamento` |
| documento | `NF-`, `REQ-` (consumo de estoque) ou `FP-` (folha) |
| origem | `Estoque`, `Contas a pagar`, `Folha` |
| valor | R$ (texto; ver erros). Sempre positivo |

Granularidade: um insumo por dia por centro de custo (consumo), diesel por dia por centro, servicos por dia, contas fixas por mes (1 a 3 lancamentos). Cobre **01/09/2024 a 30/11/2026**.

### `apontamentos_operacionais.csv` (~3.400 linhas, **com erros**) -> `fOperacoes`
| Coluna | Descricao |
|---|---|
| id_apontamento | Chave (`A000001`) |
| data | Dia da operacao (texto) |
| cod_talhao | FK para talhoes |
| cod_cultura, cod_atividade | FKs |
| area_trabalhada_ha | Area feita no dia (ha); um talhao pode levar 1 a 4 dias por operacao |
| horas_maquina | Horas de maquina (vazio quando terceirizada) |
| litros_diesel | Litros de diesel apontados (0 quando terceirizada) |
| execucao | `Propria`, `Terceirizada` ou `Terceirizada (aerea)` |

### `insumos_movimentacao.csv` (~8.400 linhas, limpo) -> `fInsumos`
Um movimento por insumo aplicado, por talhao, por dia de operacao.
| Coluna | Descricao |
|---|---|
| id_movimento | Chave (`M000001`) |
| data, cod_talhao, cod_fazenda, cod_cultura, cod_atividade | Contexto da aplicacao |
| cod_insumo | FK para insumos |
| quantidade, unidade | Quantidade aplicada |
| preco_unitario | R$ por unidade (preco do mes) |
| valor | quantidade x preco |
| id_lancamento | **Lancamento do ERP que contabiliza o consumo** (varios movimentos somam um lancamento: mesmo dia, centro e insumo) |

### `producao.csv` (204 linhas = 68 por safra, limpo) -> `fProducao`
Uma linha por safra x cultura x talhao (3 safras; milho so em 28 talhoes).
| Coluna | Descricao |
|---|---|
| safra, cod_cultura, cod_talhao, area_ha | Chaves e area |
| produtividade_orcada_sc_ha | Orcada (sc 60 kg por ha) |
| produtividade_realizada_sc_ha, producao_realizada_sc | Realizadas (**vazias na safra 2026/27**, ainda sem colheita) |
| status | `Realizada` ou `Em andamento (estimativa = orcamento)` |

### `precos_diesel_anp.csv` (282 linhas, **dado real, ANP**) -> tabela de preco de combustivel
| Coluna | Descricao |
|---|---|
| mes | Primeiro dia do mes (`01/mm/aaaa`) |
| uf | `MT`, `GO` ou `MS` |
| produto | `Diesel comum` ou `Diesel S10` |
| n_postos | Postos pesquisados |
| unidade | `R$/l` |
| preco_medio_revenda, preco_minimo_revenda, preco_maximo_revenda | R$/l, preco de revenda (posto) |
| fonte, url_fonte, data_acesso | Origem e data de acesso (obrigatorias) |

O gerador usa so `MT` + `Diesel S10`. Os demais estados/produto estao no arquivo para quem quiser comparar.

## Gabaritos (`docs/gabarito/`, **nao carregar no modelo**)

| Arquivo | Conteudo |
|---|---|
| erros_injetados.csv | Cada erro injetado: arquivo, id, tipo, campo, valor original e com erro |
| realizado_limpo.csv | Lancamentos verdadeiros (sem erros, sem duplicidade) com safra |
| orcamento_conferencia.csv | Orcado em formato longo (safra, cc, conta, mes, valor) para validar a leitura do Excel |

Detalhes dos erros: [erros-injetados.md](erros-injetados.md). Premissas do cenario: [premissas.md](premissas.md). Conferencia: [checagem-sanidade.md](checagem-sanidade.md).
