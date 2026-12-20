# Premissas do cenario

> **Todos os valores sao FICTICIOS**, criados para o projeto. A unica excecao e o preco do diesel (ANP, dado publico).
> Os custos por hectare foram calibrados apenas na **ordem de grandeza** de referencias publicas (secao 7); nao representam
> nenhuma empresa real, nem a empresa em que o autor trabalha.
> Texto gerado por `scripts/gerador/gerar_docs.py` a partir dos dados; semente fixa `20261220`.

## 1. A empresa

**Agro Santa Aurora** (ficticia): 3 fazendas no sul de Mato Grosso, cerca de **12 mil ha**, **40 talhoes**, soja na 1a safra
e milho na 2a safra (milho em ~73% da area, em 28 dos 40 talhoes). Ano-safra de **set a ago** (safra 2026/27 = set/2026 a ago/2027).

| Fazenda | Nome (ficticio) | Municipio | Talhoes | Area (ha) | Arrendada | Area com milho 2a safra (ha) | Talhoes c/ aplicacao aerea | Talhoes c/ colheita terceirizada |
|---|---|---|---|---|---|---|---|---|
| FZ01 | Fazenda Boa Vista | Itiquira | 16 | 5.000,0 | 54% | 3.511,3 | 5 | 4 |
| FZ02 | Fazenda Tres Lagoas | Pedra Preta | 14 | 4.200,0 | 31% | 3.345,5 | 6 | 7 |
| FZ03 | Fazenda Ipe Roxo | Sao Jose do Povo | 10 | 2.800,0 | 35% | 1.921,0 | 2 | 3 |
| Total |  |  | 40 | 12.000,0 | 42% | 8.777,8 | 13 | 14 |

Municipios reais do sul de MT sao usados so como cenario; fazendas, talhoes, fornecedores e pessoas sao inventados.

## 2. Safras e narrativa

Tres safras: **2024/25** e **2025/26** fechadas (set a ago completos) e **2026/27** em andamento, com realizado ate **30/11/2026**.
O orcamento das tres safras tem os 12 meses.

| Safra | Situacao | Soja orcada (sc/ha) | Soja realizada (sc/ha) | Milho orcado (sc/ha) | Milho realizado (sc/ha) | Diesel orcado (R$/l) |
|---|---|---|---|---|---|---|
| 2024/25 | fechada | 62,0 | 64,2 | 110,0 | 111,8 | 5,84 |
| 2025/26 | fechada | 62,0 | 57,7 | 110,0 | 103,1 | 5,89 |
| 2026/27 | em andamento (realizado ate 30/11/2026) | 63,0 | - | 112,0 | - | 6,70 |

Narrativa de cada safra (realizado contra orcado; as causas sao premissas do gerador, os efeitos aparecem nos dados):

| Safra | O que aconteceu (ficticio) |
|---|---|
| 2024/25 | Fertilizantes ~7% mais caros que o orcado; defensivos com dose +3%; pecas de manutencao +6%; viagens bem abaixo do orcado. Produtividade da soja acima do orcamento. |
| 2025/26 | Inicio seco: plantio da soja atrasado ~8 dias, mais aplicacoes de defensivos (dose +10%) e menos produtividade (soja ~58 sc/ha, milho ~103 sc/ha). Fertilizantes ~7% mais baratos que o orcado, o que compensa parte do estouro. **Diesel acima do orcado** porque o preco real da ANP subiu a partir de mar/2026 (mais litros por ha: +4%). |
| 2026/27 | Safra em andamento: so soja (preparo, plantio, tratos iniciais) e custos fixos ate nov/26. Fertilizantes +4%, defensivos +5% de dose. Diesel acima do orcado (ANP em alta no segundo semestre de 2026). |

## 3. Diesel (dado real, ANP)

- **Fonte:** ANP, Levantamento de Precos de Combustiveis, serie mensal por Estado (preco medio de revenda, R$/l), recorte MT/GO/MS, diesel comum e S10, a partir de jan/2023.
- **URL:** https://www.gov.br/anp/pt-br/assuntos/precos-e-defesa-da-concorrencia/precos/precos-revenda-e-de-distribuicao-combustiveis/shlp/mensal/mensal-estados-desde-jan2013.xlsx
- **Data de acesso:** 20/12/2026. Serie disponivel ate nov/2026.
- **Como o projeto usa:** preco realizado = preco medio ANP **MT, diesel S10**, do mes, menos **4% de desconto** de distribuidor (premissa ficticia) e pequena variacao de lote.
  Preco orcado da safra = media ANP S10 MT de jun a ago anteriores a safra, tambem com o desconto.
- Referencia: media S10 MT jun-ago/2024 = R$ 6,09/l; jun-ago/2025 = R$ 6,14/l; jun-ago/2026 = R$ 6,98/l.
- O preco e **medio estadual de revenda (posto)**, nao o preco que uma fazenda paga na compra a granel; por isso o desconto e uma premissa, nao um dado.
- Para atualizar: `python scripts/gerador/baixar_anp.py` (e depois rodar o gerador de novo; os valores do diesel mudam).

## 4. Operacoes, doses e consumo (por hectare, base orcada)

Soja (11 operacoes) e milho 2a safra (8 operacoes) em `scripts/gerador/gerar_dados.py` (`PASSES`), com janela de datas, doses e litros de diesel por ha:

- **Soja:** calagem, dessecacao, plantio e adubacao de base (set-nov), herbicida pos, foliar, 3 fungicidas, 2 inseticidas, colheita (jan-mar). ~49 l diesel/ha.
- **Milho 2a safra:** plantio e adubacao (jan-mar, depois da colheita da soja no mesmo talhao), herbicida, 2 inseticidas, cobertura de ureia, 2 fungicidas, colheita (jun-ago). ~41 l diesel/ha.
- ~30% dos talhoes recebem fungicida/inseticida tardio por **aviao** (servico terceirizado) e ~25% tem **colheita terceirizada**; nesses casos nao ha diesel proprio.
- Cada operacao e dividida em 1 a 4 dias de trabalho por talhao (apontamentos). Doses e precos realizados variam por talhao/mes (ruido ficticio de ~4% e ~1,5%).

As doses e precos unitarios orcados de cada item estao em `data/raw/orcamento_premissas.csv`.

## 5. Custo orcado por hectare (R$/ha, por conta, centros produtivos SOJ e MIL)

Soja = 12.000 ha; milho = 8.778 ha. Frota/oficina e administracao ficam em centros proprios (tabela seguinte).

| Conta | Descricao | 24/25 soja | 24/25 milho | 25/26 soja | 25/26 milho | 26/27 soja | 26/27 milho |
|---|---|---|---|---|---|---|---|
| 1.01.001 | Sementes de soja | 408 | 0 | 428 | 0 | 440 | 0 |
| 1.01.002 | Sementes de milho | 0 | 510 | 0 | 536 | 0 | 551 |
| 1.01.003 | Tratamento de sementes e inoculantes | 82 | 58 | 86 | 61 | 89 | 63 |
| 1.02.001 | Fertilizantes fosfatados | 1.270 | 539 | 1.320 | 560 | 1.231 | 522 |
| 1.02.002 | Fertilizantes potassicos | 442 | 236 | 460 | 246 | 429 | 229 |
| 1.02.003 | Fertilizantes nitrogenados | 0 | 670 | 0 | 696 | 0 | 650 |
| 1.02.004 | Calcario e gesso | 87 | 0 | 91 | 0 | 95 | 0 |
| 1.02.005 | Micronutrientes e foliares | 76 | 0 | 79 | 0 | 74 | 0 |
| 1.03.001 | Herbicidas | 176 | 92 | 180 | 94 | 178 | 93 |
| 1.03.002 | Fungicidas | 622 | 344 | 634 | 351 | 628 | 347 |
| 1.03.003 | Inseticidas | 197 | 152 | 201 | 155 | 199 | 153 |
| 1.03.004 | Adjuvantes e oleos | 53 | 35 | 54 | 36 | 54 | 35 |
| 1.04.001 | Consultoria agronomica | 48 | 40 | 51 | 42 | 53 | 44 |
| 1.04.002 | Analises de solo e foliares | 14 | 10 | 15 | 11 | 15 | 11 |
| 2.01.001 | Diesel S10 | 239 | 187 | 241 | 189 | 274 | 215 |
| 2.03.002 | Safristas e diaristas | 55 | 40 | 58 | 42 | 60 | 44 |
| 2.03.003 | Alimentacao e alojamento | 38 | 28 | 40 | 30 | 42 | 31 |
| 2.04.001 | Aplicacao aerea | 43 | 44 | 45 | 47 | 47 | 49 |
| 2.04.002 | Colheita terceirizada | 84 | 93 | 89 | 99 | 92 | 102 |
| 2.04.003 | Frete e transporte | 211 | 396 | 223 | 420 | 236 | 444 |
| 2.04.004 | Secagem e armazenagem | 56 | 176 | 59 | 187 | 62 | 197 |
| 2.05.001 | Arrendamento de terras | 589 | 0 | 625 | 0 | 648 | 0 |
|  | **Total direto (centros SOJ e MIL)** | **4.791** | **3.650** | **4.981** | **3.799** | **4.946** | **3.779** |

Contas que ficam em centros indiretos (R$ por **hectare fisico**, 12.000 ha):

| Conta | Descricao | orcado 24/25 (R$/ha fisico) | orcado 25/26 | orcado 26/27 |
|---|---|---|---|---|
| 2.01.002 | Lubrificantes e graxas | 55 | 58 | 60 |
| 2.02.001 | Pecas e componentes | 280 | 297 | 308 |
| 2.02.002 | Pneus e esteiras | 80 | 85 | 88 |
| 2.02.003 | Oficina terceirizada | 100 | 106 | 110 |
| 2.03.001 | Salarios de operadores | 540 | 572 | 594 |
| 3.xx | Administracao central (todas as contas 3.*) - R$ por ha fisico | 405 | 429 | 445 |

Orcamento total (todos os centros): 2024/25 = R$ 107.047.179; 2025/26 = R$ 111.691.303; 2026/27 = R$ 111.801.645.
Reajuste geral do orcamento entre safras: 2025/26 +6%, 2026/27 +10% sobre a base 2024/25 (inflacao ficticia); insumos tem indices proprios.

Regras dos custos:

- **Insumos (contas 1.01 a 1.03):** de baixo para cima: dose/ha x preco x area aplicada, linha a linha em `insumos_movimentacao.csv`; cada linha esta ligada a um lancamento do ERP (`id_lancamento`).
- **Diesel (2.01.001):** litros apontados x preco ANP do mes.
- **Servicos (2.04.*):** aviao R$ 42/ha; colheita terceirizada R$ 260/ha (soja) e R$ 230/ha (milho); frete R$ 3,40/sc (soja) e R$ 3,60/sc (milho); secagem/armazenagem R$ 0,90/sc e R$ 1,60/sc (base 2024/25, reajustados pelo indice geral); frete e secagem dependem da producao colhida.
- **Arrendamento (2.05.001):** 12 sc de soja/ha x R$ 118/sc (preco de referencia ficticio) sobre os talhoes arrendados; 2 parcelas (dez e abr), no centro de custo da soja.
- **Frota e oficina (centros FRT):** pecas, pneus, oficina, lubrificantes e salarios de operadores; sao custo **indireto** a ser rateado por area cultivada na F4.
- **Administracao (ADM-CEN):** custo fixo anual (~R$ 4,9 mi na base 2024/25), contas 3.*, a ratear por area na F4.
- Contas **top-down** (pecas, salarios, consultoria, safristas, alimentacao, administrativas): orcado = R$/ha ou valor anual x perfil mensal; realizado = orcado x vies da safra x variacao aleatoria.

## 6. Producao e produtividade

Orcado: soja 62 sc/ha (63 em 2026/27); milho 110 sc/ha (112 em 2026/27). Realizado por talhao com variacao de ~5% e solo arenoso ~7% abaixo;
no milho, plantio apos a janela reduz a produtividade (0,35% por dia de atraso). A producao de 2026/27 ainda nao existe (colheita a partir de jan/2027).
Sacas de 60 kg. **Nao ha preco de venda nem receita** nesta etapa (so custos).

## 7. Referencias de ordem de grandeza (nao sao dados do projeto)

Os valores abaixo vem de noticias que reproduzem os estudos do **IMEA/Senar-MT (CPA-MT)**; confira os numeros no relatorio original do IMEA antes de citar.

| Referencia (MT) | Ordem de grandeza reportada |
|---|---|
| Soja 2026/27 | custeio ~R$ 4.200 a 4.435/ha; custo operacional efetivo (COE) ~R$ 6.012/ha; custo total ~R$ 8.171/ha |
| Soja 2025/26 | custo total ~R$ 7.658/ha |
| Milho 2a safra 2025/26 | custeio ~R$ 3.295 a 3.320/ha; COE ~R$ 4.783 a 4.806/ha; custo operacional total ~R$ 5.372 a 5.394/ha; produtividade projetada ~116,6 sc/ha |

Fontes consultadas (acesso em 20/12/2026):

- Revista Cultivar, "Custos da safra 2025/26 sobem em Mato Grosso": https://revistacultivar.com.br/noticias/custos-da-safra-2025-26-sobem-em-mato-grosso
- CNA, "Custo da soja sobe e rentabilidade deve cair 35% na safra 26/27, aponta estudo do Imea/Senar-MT": https://cnabrasil.org.br/noticias/custo-da-soja-sobe-e-rentabilidade-deve-cair-35-na-safra-26-27-aponta-estudo-do-imea-senar-mt
- CNA, "Imea e Senar-MT divulgam resultados do CPA 2025/26": https://cnabrasil.org.br/noticias/imea-e-senar-mt-divulgam-resultados-do-cpa-2025-26-e-revelam-cenarios-de-custos-e-rentabilidade
- Conab: usada so como **metodologia** de custo de producao (categorias COE, COT e custo total). Nao foram usados valores por hectare da Conab para MT.

Comparacao: no gerador, o custo direto da soja fica em ~R$ 4.900/ha e o do milho em ~R$ 3.800/ha; com frota e administracao rateadas por area
(rateio simples, so para conferir; o definitivo e da F4) ficam em ~R$ 5.850/ha (soja) e ~R$ 4.700/ha (milho). **Mesma ordem de grandeza** das referencias,
sem a pretensao de reproduzi-las: depreciacao, custo de oportunidade e despesas financeiras nao estao no cenario.

## 8. Limites conhecidos

- Sem depreciacao, juros, impostos sobre receita e preco de venda.
- Moeda sem inflacao explicita dentro da safra (os indices sao por safra).
- Um unico preco de diesel (MT, S10) para todas as fazendas.
- Nao ha estoque de insumos: o consumo e o custo (compra e consumo coincidem).
