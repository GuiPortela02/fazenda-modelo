# Fazenda Modelo

Projeto aberto de **analise de custos agricolas em Power BI**, com dados 100% ficticios de uma empresa de graos do sul de Mato Grosso
(**Agro Santa Aurora**: 3 fazendas, ~12 mil ha, 40 talhoes, soja + milho 2a safra), criado por Guilherme Portela (*Dados no Agro*).

> **Aviso:** todos os dados sao ficticios e gerados por script, **exceto** o preco do diesel, que vem de dados publicos da ANP (fonte e data de acesso em `docs/premissas.md`).
> Nada aqui e dado de empregador, cliente ou empresa real.

## Estado do projeto

| Fase | Conteudo | Situacao |
|---|---|---|
| F1 | Cenario e dados (gerador, `data/raw/`, premissas, dicionario, checagem) | **feita e aprovada** |
| F2 | Power Query: carga, limpeza dos erros injetados, calendario de ano-safra (projeto PBIP/TMDL) | **feita e aprovada** |
| F3 | Modelo semantico: relacionamentos em estrela, `SEM CADASTRO`, formatos, pastas, descricoes | **feita e aprovada** |
| F4 | Medidas DAX: tabela `_Medidas` (52 medidas em pastas), orcado x realizado, acumulado da safra, safra anterior, R$/ha com rateio separado, preco x quantidade dos insumos, diesel S10 MT | **feita e aprovada** |
| F5 | Relatorio visual para a diretoria: 5 paginas (uma pergunta por pagina), tema "Dados no Agro - Solo e Sinal", prints em `docs/prints/` | **feita e aprovada** (106 conferencias de numeros OK + modelo 73 OK) |
| F6 | Preparacao para publicar: autoria, README, varredura, rascunho em [docs/publicacao.md](docs/publicacao.md) | **feita** (aguardando o autor publicar) |

Repositorio **local**: ainda nao publicado no GitHub.

## Objetivo

Mostrar, passo a passo e com arquivos que voce pode abrir, como sair de um export de ERP sujo ate um relatorio de custos para a diretoria: gerar e limpar os dados (Power Query), modelar em estrela, escrever as medidas (DAX) e contar a historia pelos desvios (orcado x realizado, preco x quantidade). Tudo versionavel em Git (formato PBIP, arquivos de texto).

## O relatorio

Cada pagina responde a uma pergunta da diretoria, contada pelos desvios (realizado - orcado). Numeros ficticios; paginas, tema e decisoes em [docs/relatorio.md](docs/relatorio.md).

| Pagina | Pergunta |
|---|---|
| 1. Visao executiva | A safra esta dentro do orcado? |
| 2. Contas e centros de custo | Quais contas e centros de custo explicam o desvio? |
| 3. Custo por hectare | Quanto custa cada hectare, por cultura, fazenda e talhao? |
| 4. Preco x quantidade | O desvio dos insumos veio do preco ou da dose? |
| 5. Insumos e combustivel | Compramos diesel e insumos melhor que o previsto? |

![Pagina 1: visao executiva (dados ficticios)](docs/prints/p1-visao-executiva.png)

Outras paginas: [contas e centros de custo](docs/prints/p2-contas-e-centros-de-custo.png) ·
[custo por hectare](docs/prints/p3-custo-por-hectare.png) ·
[preco x quantidade](docs/prints/p4-preco-x-quantidade.png) ·
[insumos e diesel](docs/prints/p5-insumos-e-diesel.png)

## Licencas

O repositorio usa duas licencas, por tipo de conteudo:

| O que | Licenca | Arquivo |
|---|---|---|
| Codigo: `scripts/` e arquivos do projeto Power BI (`FazendaModelo.*`) | **MIT** | [LICENSE](LICENSE) |
| Dados e documentacao: `data/` e `docs/` | **CC BY 4.0** (use livremente, citando o autor) | [LICENSE-DATA](LICENSE-DATA) |

Autor: Guilherme Portela. O preco do diesel (`data/raw/precos_diesel_anp.csv`) e dado publico da ANP e continua sujeito a fonte original.

## Como abrir o projeto (Power BI Desktop)

1. Abra `FazendaModelo.pbip` no Power BI Desktop (o projeto e uma pasta de arquivos de texto, nao um `.pbix`).
2. **Troque o parametro `pPastaDados`** para a pasta `data/raw` do seu computador (veja abaixo). Sem isso a carga falha.
3. Clique em **Atualizar**.

### Como trocar a pasta dos dados (`pPastaDados`)

O caminho da pasta de dados fica em um unico lugar, o parametro `pPastaDados`. Todas as consultas leem dele.
O valor padrao e `C:\FazendaModelo\data\raw` (um caminho neutro, sem nome de usuario).

- **No Power BI:** Inicio > Transformar dados > Gerenciar parametros > `pPastaDados` > cole o caminho da pasta `data\raw` deste repositorio > Fechar e aplicar.
- **Ou, sem abrir o Power BI:** edite a primeira linha de `FazendaModelo.SemanticModel/definition/expressions.tmdl`.
- **Atalho:** crie um link para o repositorio no caminho padrao: `mklink /J C:\FazendaModelo "C:\caminho\do\repositorio"` (prompt de comando).

Detalhes de cada consulta: [docs/power-query.md](docs/power-query.md).

## Estrutura

```
FazendaModelo.pbip             abre o projeto no Power BI Desktop
FazendaModelo.SemanticModel/   modelo semantico: consultas do Power Query e tabelas (TMDL)
FazendaModelo.Report/          relatorio (PBIR, 5 paginas); tema em StaticResources/RegisteredResources/
data/raw/                      fontes simuladas (CSV padrao ERP brasileiro + orcamento.xlsx)
scripts/gerador/               gerador (semente fixa), baixar_anp.py, checagem.py, gerar_docs.py
scripts/relatorio/             gerar_relatorio.py (escreve as paginas do relatorio), capturar.ps1 + recortar.py (prints)
scripts/validacao/             exportar_tabelas.ps1 + validar_f2.py (Power Query x gabarito), validar_modelo.ps1 (modelo), consultar_medidas.ps1 + conferir_medidas.py (medidas), rodar_consultas.ps1 + conferir_relatorio.py (relatorio)
docs/                          premissas, dicionario, erros injetados, checagem, ambiente, power-query, validacao-f2, modelo, validacao-f3, medidas, validacao-f4, relatorio, validacao-f5, prints/, gabarito/
```

## Como reproduzir

**Dados** (Python 3.12):

```powershell
pip install -r scripts/gerador/requirements.txt
python scripts/gerador/gerar_dados.py
```n
A saida e identica a cada execucao (semente fixa). Detalhes em [docs/ambiente.md](docs/ambiente.md).

**Validacoes** (Windows, com o projeto aberto no Power BI Desktop e o `pPastaDados` ajustado). Comandos e criterios em [docs/validacao-f2.md](docs/validacao-f2.md), [docs/validacao-f3.md](docs/validacao-f3.md) e [docs/validacao-f5.md](docs/validacao-f5.md):

```powershell
powershell -File scripts/validacao/validar_modelo.ps1        # modelo: 73 testes
python scripts/validacao/conferir_relatorio.py              # numeros do relatorio x medidas: 106 conferencias
```

## Documentacao

- [Premissas do cenario](docs/premissas.md)
- [Dicionario de dados](docs/dicionario-de-dados.md)
- [Erros injetados (e como conferir)](docs/erros-injetados.md)
- [Checagem de sanidade](docs/checagem-sanidade.md)
- [Power Query: o que cada consulta faz](docs/power-query.md)
- [Validacao da F2 contra o gabarito](docs/validacao-f2.md)
- [Modelo semantico (estrela, relacionamentos, grao)](docs/modelo.md)
- [Validacao da F3 (integridade e filtros)](docs/validacao-f3.md)
- [Medidas DAX (pastas, grao, rateio, preco x quantidade, diesel)](docs/medidas.md)
- [Validacao da F4 (medidas x contas independentes)](docs/validacao-f4.md)
- [Relatorio visual: paginas, tema e decisoes](docs/relatorio.md)
- [Validacao da F5 (numeros do relatorio x F4)](docs/validacao-f5.md)
