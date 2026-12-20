# Checagem de sanidade - Fase F1

Gerado por `scripts/gerador/checagem.py`, lendo apenas `data/raw/` (como o Power BI leria) e comparando com `docs/gabarito/`.
Todos os valores sao ficticios (exceto o diesel da ANP).

## 1. Cadastros

- OK   3 fazendas
- OK   40 talhoes
- OK   area total = 12.000 ha (12,000.0 ha)
- OK   area por fazenda confere com o cadastro
- OK   area arrendada entre 25% e 45% (41.6%)

- Soja: 12,000.0 ha | Milho 2a safra: 8,777.8 ha (73.1% da area) | 28 talhoes com milho

## 2. Orcamento (orcamento.xlsx, uma aba por safra)

- OK   3 abas (2024-25, 2025-26, 2026-27), meses nas colunas
- OK   soma das abas = gabarito do gerador (2024/25: 107.047.178,84; 2025/26: 111.691.302,54; 2026/27: 111.801.645,27)
- OK   todos os centros de custo e contas do orcamento existem nos cadastros

## 3. Lancamentos realizados (ERP)

- 8897 linhas no arquivo; 8835 lancamentos verdadeiros (gabarito); datas de 01/09/2024 a 30/11/2026
- OK   2026/27 so tem realizado ate 30/11/2026 (ultimo dia 30/11/2026)

### 3.1 Erros injetados: detectado no arquivo x documentado no gabarito

| tipo | detectado_no_arquivo | documentado_no_gabarito | confere |
|---|---|---|---|
| data_em_texto (formato diferente de dd/MM/aaaa) | 133 | 133 | sim |
| conta_inativa | 71 | 71 | sim |
| cc_sem_cadastro | 53 | 53 | sim |
| valor_formato (R$ ou ponto decimal) | 27 | 27 | sim |
| valor_nulo | 9 | 9 | sim |
| duplicidade_exata (mesma linha, mesmo id) | 35 | 35 | sim |
| duplicidade_documento (id novo) | 27 | 27 | sim |

Total de erros documentados em lancamentos: 620 (fornecedor_variacao: 265, nao afeta valores). Em apontamentos: 68.

### 3.2 Total por safra: arquivo bruto x limpeza simples x verdade

| safra | bruto (com erros) | verdade (gabarito) | apos limpeza simples | diferenca | so valores nulos explicam? |
|---|---|---|---|---|---|
| 2024/25 | 111.901.513,84 | 111.082.218,50 | 110.877.028,67 | -205.189,83 | sim |
| 2025/26 | 111.622.567,33 | 111.452.639,08 | 111.245.737,37 | -206.901,71 | sim |
| 2026/27 | 39.547.065,50 | 39.423.879,53 | 39.417.590,03 | -6.289,50 | sim |

O bruto fica acima da verdade por causa das duplicidades; a limpeza simples (datas, valores, duplicidade) recupera a verdade, exceto pelos valores nulos (perdidos).

### 3.3 Orcado x realizado por safra

| safra | orcado_safra_completa | realizado | desvio_% |
|---|---|---|---|
| 2024/25 | 107.047.178,84 | 111.082.218,50 | +3.8% |
| 2025/26 | 111.691.302,54 | 111.452.639,08 | -0.2% |
| 2026/27 | 111.801.645,27 | 39.423.879,53 | -64.7% |

2026/27 e parcial: realizado ate nov/26 = 39.423.879,53 contra orcado de set a nov/26 = 38.029.962,76 (+3.7%).

### 3.4 Desvio por grupo de contas (safras fechadas)

| safra | grupo | orcado | realizado | desvio % |
|---|---|---|---|---|
| 2024/25 | 1.01 Sementes e tratamentos | 10.865.790,42 | 10.758.224,95 | -1.0% |
| 2024/25 | 1.02 Fertilizantes e corretivos | 35.195.921,00 | 37.450.918,91 | +6.4% |
| 2024/25 | 1.03 Defensivos agricolas | 18.044.380,49 | 18.917.093,02 | +4.8% |
| 2024/25 | 1.04 Assistencia tecnica | 1.182.890,00 | 1.235.110,24 | +4.4% |
| 2024/25 | 2.01 Combustiveis e lubrificantes | 5.170.682,63 | 5.393.671,49 | +4.3% |
| 2024/25 | 2.02 Maquinas e implementos | 5.520.000,00 | 5.824.478,48 | +5.5% |
| 2024/25 | 2.03 Mao de obra operacional | 8.192.890,43 | 8.355.339,81 | +2.0% |
| 2024/25 | 2.04 Servicos terceirizados | 10.944.252,59 | 11.143.130,18 | +1.8% |
| 2024/25 | 2.05 Arrendamentos | 7.070.371,20 | 7.070.371,20 | +0.0% |
| 2024/25 | 3.01 Pessoal administrativo | 2.280.000,08 | 2.354.791,83 | +3.3% |
| 2024/25 | 3.02 Servicos e utilidades | 2.200.000,00 | 2.205.271,43 | +0.2% |
| 2024/25 | 3.03 Impostos e taxas | 380.000,00 | 373.816,96 | -1.6% |
| 2025/26 | 1.01 Sementes e tratamentos | 11.409.079,91 | 11.508.622,03 | +0.9% |
| 2025/26 | 1.02 Fertilizantes e corretivos | 36.591.424,47 | 33.487.220,29 | -8.5% |
| 2025/26 | 1.03 Defensivos agricolas | 18.405.268,11 | 20.024.488,36 | +8.8% |
| 2025/26 | 1.04 Assistencia tecnica | 1.253.863,39 | 1.300.957,34 | +3.8% |
| 2025/26 | 2.01 Combustiveis e lubrificantes | 5.248.901,51 | 5.938.919,21 | +13.1% |
| 2025/26 | 2.02 Maquinas e implementos | 5.851.200,00 | 6.299.321,19 | +7.7% |
| 2025/26 | 2.03 Mao de obra operacional | 8.684.463,81 | 9.128.170,42 | +5.1% |
| 2025/26 | 2.04 Servicos terceirizados | 11.600.907,79 | 10.938.825,87 | -5.7% |
| 2025/26 | 2.05 Arrendamentos | 7.494.593,48 | 7.512.222,25 | +0.2% |
| 2025/26 | 3.01 Pessoal administrativo | 2.416.800,07 | 2.445.158,57 | +1.2% |
| 2025/26 | 3.02 Servicos e utilidades | 2.332.000,00 | 2.464.475,45 | +5.7% |
| 2025/26 | 3.03 Impostos e taxas | 402.800,00 | 404.258,10 | +0.4% |

## 4. Custo por hectare (centros de custo diretos; FRT e ADM ainda sem rateio)

| safra | SOJ realizado R$/ha | SOJ orcado R$/ha | MIL realizado R$/ha | MIL orcado R$/ha | FRT R$/ha fisico | ADM R$/ha fisico |
|---|---|---|---|---|---|---|
| 2024/25 | 4.974 | 4.791 | 3.789 | 3.650 | 1.090 | 421 |
| 2025/26 | 4.906 | 4.981 | 3.757 | 3.799 | 1.187 | 447 |
| 2026/27 | 2.785 | 4.946 | 12 | 3.779 | 341 | 150 |

2026/27 e parcial (set a nov/26), por isso o R$/ha realizado e bem menor que o orcado da safra inteira.

Custo total por ha com rateio **simples** de frota e administracao por area cultivada (so para sanidade; o rateio definitivo e da F4):

| safra | cultura | direto | frota_rateada | adm_rateada | total |
|---|---|---|---|---|---|
| 2024/25 | SOJ | 4.974 | 629 | 243 | 5.847 |
| 2024/25 | MIL | 3.789 | 629 | 243 | 4.662 |
| 2025/26 | SOJ | 4.906 | 686 | 258 | 5.849 |
| 2025/26 | MIL | 3.757 | 686 | 258 | 4.700 |

Referencia de ordem de grandeza (IMEA/Senar-MT, CPA-MT 2025/26, citada em `docs/premissas.md`): soja ~ R$ 6.000/ha de custo operacional efetivo; milho 2a safra ~ R$ 4.800/ha. Os valores deste projeto sao ficticios e so devem estar na mesma ordem de grandeza.

## 5. Outras fontes

- OK   cada movimento de insumo liga a um lancamento e soma igual ao lancamento (bottom-up) (8379 movimentos em 4694 lancamentos)
- OK   diesel ANP: MT, S10, ate nov/2026, com fonte, URL e data de acesso (282 linhas; acesso em 20/12/2026)

Apontamentos: erros injetados x detectados

| tipo | detectado | documentado | confere |
|---|---|---|---|
| data_em_texto | 34 | 34 | sim |
| talhao_sem_cadastro | 27 | 27 | sim |
| area_acima_do_talhao | 7 | 7 | sim |

Litros de diesel apontados por safra: 2024/25: 771.122 l; 2025/26: 805.430 l; 2026/27: 259.117 l

Producao realizada (safras fechadas):

| safra | cod_cultura | area | sc | sc_ha |
|---|---|---|---|---|
| 2024/25 | MIL | 8.778 | 981.568 | 111.8 |
| 2024/25 | SOJ | 12.000 | 770.888 | 64.2 |
| 2025/26 | MIL | 8.778 | 905.327 | 103.1 |
| 2025/26 | SOJ | 12.000 | 692.120 | 57.7 |

## Resultado

**TODOS OS TESTES PASSARAM**
