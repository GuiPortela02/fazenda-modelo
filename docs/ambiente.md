# Ambiente e versoes

Registro do que foi usado para construir e testar cada fase. Atualizar a cada fase.

## Fase F1 (cenario e dados) - 20/12/2026

| Item | Versao |
|---|---|
| Python | 3.12.10 |
| pandas / numpy / openpyxl | 3.1.2 / 2.5.5 / 3.1.5 (minimos em `scripts/gerador/requirements.txt`) |
| Git | 2.55 (repositorio **somente local**, sem remoto) |
| Power BI Desktop instalado na maquina | 2.155.756.0 (26.06) - **ainda nao usado nesta fase** |
| Semente do gerador | `20261220` |

Reproduzir do zero (pasta `scripts/gerador/`):

```
pip install -r requirements.txt
python baixar_anp.py     # opcional: baixa o diesel da ANP (os valores mudam se a ANP revisar a serie)
python gerar_dados.py    # gera data/raw/* e docs/gabarito/*   (saida identica a cada execucao)
python checagem.py       # confere tudo e grava docs/checagem-sanidade.md
python gerar_docs.py     # regera docs/premissas.md e docs/erros-injetados.md
```

## A preencher na Fase F2 (PBIP / TMDL)

- [ ] Versao exata do Power BI Desktop usada para salvar o PBIP.
- [ ] Foi preciso ativar algum recurso em **Opcoes > Recursos de visualizacao** (por exemplo, "Salvar como projeto do Power BI (.pbip)" e "Armazenar modelo semantico no formato TMDL")? Registrar quais e se o botao continuava marcado como "(visualizacao)" naquela versao.
- [ ] Nao escrever em README, docs ou posts que PBIP/TMDL e "GA" (disponibilidade geral) sem confirmar nas notas de versao oficiais da Microsoft; as fontes divergem.
