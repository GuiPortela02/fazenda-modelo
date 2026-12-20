# Fazenda Modelo

Projeto aberto de **analise de custos agricolas em Power BI**, com dados 100% ficticios de uma empresa de graos do sul de Mato Grosso
(**Agro Santa Aurora**: 3 fazendas, ~12 mil ha, 40 talhoes, soja + milho 2a safra), criado por Guilherme Portela (*Dados no Agro*).

> **Aviso:** todos os dados sao ficticios e gerados por script, **exceto** o preco do diesel, que vem de dados publicos da ANP (fonte e data de acesso em `docs/premissas.md`).
> Nada aqui e dado de empregador, cliente ou empresa real.

## Estado do projeto

| Fase | Conteudo | Situacao |
|---|---|---|
| F1 | Cenario e dados (gerador, `data/raw/`, premissas, dicionario, checagem) | **feita** (local, aguardando validacao) |
| F2 | Modelo semantico (PBIP/TMDL), estrela, calendario de ano-safra | a fazer |
| F3+ | Medidas DAX, relatorio, rateio, documentacao | a fazer |

Repositorio **local**: ainda nao publicado. Licenca a definir antes de qualquer publicacao (sugestao do blueprint: MIT para codigo, CC BY 4.0 para dados e docs).

## Estrutura

```
FazendaModelo.SemanticModel/   modelo semantico (F2, TMDL)
FazendaModelo.Report/          relatorio (F2+)
data/raw/                      fontes simuladas (CSV padrao ERP brasileiro + orcamento.xlsx)
scripts/gerador/               gerador (semente fixa), baixar_anp.py, checagem.py, gerar_docs.py
docs/                          premissas, dicionario de dados, erros injetados, checagem, ambiente, gabarito/
```

## Como reproduzir os dados

Ver [docs/ambiente.md](docs/ambiente.md). Resumo: `pip install -r scripts/gerador/requirements.txt`, depois `python scripts/gerador/gerar_dados.py`.
A saida e identica a cada execucao (semente fixa).

## Documentacao

- [Premissas do cenario](docs/premissas.md)
- [Dicionario de dados](docs/dicionario-de-dados.md)
- [Erros injetados (e como conferir)](docs/erros-injetados.md)
- [Checagem de sanidade](docs/checagem-sanidade.md)
