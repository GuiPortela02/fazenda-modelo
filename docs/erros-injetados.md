# Erros injetados (gabarito)

Dados de ERP reais vem sujos. Para que as analises tenham o que limpar (e para que cada correcao possa ser conferida), o gerador injeta erros tipicos
em `lancamentos_realizados.csv` e `apontamentos_operacionais.csv`. **Todos estao documentados** em `docs/gabarito/erros_injetados.csv`
(arquivo, id do registro, tipo, campo, valor original, valor com erro). Os arquivos de `data/raw/` ja contem os erros; o orcamento, os cadastros,
os insumos, a producao e o diesel estao limpos.

| Arquivo | Tipo | Qtd | O que e | Como tratar |
|---|---|---|---|---|
| apontamentos_operacionais.csv | area_acima_do_talhao | 7 | Area trabalhada maior que a area do talhao (virgula deslocada, x10) | Regra de validacao: area trabalhada por dia <= area do talhao. |
| apontamentos_operacionais.csv | data_em_texto | 34 | Data fora do padrao dd/MM/aaaa (AAAA-MM-DD, dd/MM/aa ou dd.MM.aaaa) | Power Query: tratar a coluna como texto e converter por regra; conferir datas nulas depois da conversao. |
| apontamentos_operacionais.csv | talhao_sem_cadastro | 27 | Talhao inexistente em `cadastro_talhoes.csv` (minuscula, espaco, codigo T99) | Normalizar e tratar o restante. |
| lancamentos_realizados.csv | cc_sem_cadastro | 53 | Centro de custo que nao existe em `cadastro_centros_custo.csv` (minuscula, espaco, sem hifen, codigo antigo) | Normalizar (maiuscula, trim) e tratar o que sobrar como 'Sem cadastro' em vez de perder a linha. |
| lancamentos_realizados.csv | conta_inativa | 71 | Lancamento em conta desativada (1.99.001, 2.99.001, 3.99.001; `ativo = N` desde 31/12/2023) | Mapear para a conta correta ou isolar para revisao; relatorio de qualidade de dados. |
| lancamentos_realizados.csv | data_em_texto | 133 | Data fora do padrao dd/MM/aaaa (AAAA-MM-DD, dd/MM/aa ou dd.MM.aaaa) | Power Query: tratar a coluna como texto e converter por regra; conferir datas nulas depois da conversao. |
| lancamentos_realizados.csv | duplicidade_documento | 27 | Mesmo documento, data, conta, centro e valor, com `id_lancamento` novo | Remover por (documento, data, conta, cc, valor). |
| lancamentos_realizados.csv | duplicidade_exata | 35 | Linha repetida identica, com o mesmo `id_lancamento` | Remover por chave. |
| lancamentos_realizados.csv | fornecedor_variacao | 265 | Nome do fornecedor com caixa, espaco ou pontuacao diferentes (nao altera valores) | Padronizar (trim/maiuscula) antes de agrupar por fornecedor. |
| lancamentos_realizados.csv | valor_formato | 27 | Valor com prefixo `R$ ` e separador de milhar, ou com ponto decimal | Converter texto em numero com regra explicita. |
| lancamentos_realizados.csv | valor_nulo | 9 | Valor em branco | Nao e possivel recuperar; sinalizar e quantificar. |

Total: **620** em lancamentos (de 8897 linhas) e **68** em apontamentos (de 3404 linhas).

## Conferencia

- `scripts/gerador/checagem.py` detecta cada tipo **de forma independente**, lendo so `data/raw/`, e confere com o gabarito (resultado em `docs/checagem-sanidade.md`).
- `docs/gabarito/realizado_limpo.csv` e a "verdade": os lancamentos sem erro. Uma limpeza simples (datas, valores, remocao de duplicidades) reproduz a verdade, exceto pelos valores nulos.
- Os erros sao sorteados com semente fixa: a mesma execucao gera sempre os mesmos erros nas mesmas linhas.
- **O gabarito e material do projeto e pode ser publicado** (e util para quem quiser reproduzir a limpeza), mas nao deve ser carregado no modelo semantico.
