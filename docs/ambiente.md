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

## Fase F2 (Power Query, PBIP / TMDL) - 20/12/2026

| Item | Versao / situacao |
|---|---|
| Power BI Desktop | **2.155.756.0 (26.06)**, interface em portugues, 64 bits |
| Formato do projeto | PBIP com modelo semantico em **TMDL** (`definition.pbism` versao 4.2) e relatorio em **PBIR** (`definition.pbir` versao 4.0) |
| Python / pandas (so para a validacao) | 3.12.10 / 3.1.2 |
| PowerShell | 5.1 (Windows) |

**Recursos de visualizacao (Opcoes > Recursos de visualizacao), conferido nesta versao:**

- Nao foi preciso ativar nada: ao salvar pela primeira vez, o Desktop ja ofereceu "Arquivos de projeto do Power BI (*.pbip)" e gravou em TMDL e PBIR por padrao.
- As tres opcoes continuam **listadas nessa pagina**, que diz que os recursos "estao disponiveis para teste" e "podem ser alterados ou removidos em versoes futuras", e **ja vem marcadas**:
  - "Opcao de salvar projeto do Power BI (.pbip)"
  - "Armazenar modelo semantico usando o formato TMDL"
  - "Armazene relatorios usando formato de metadados aprimorado (PBIR)"
- Nesta tela as opcoes nao trazem o texto "(visualizacao)" ao lado; o aviso e o da pagina inteira. **Nao ha confirmacao de "disponibilidade geral (GA)"**: por isso README, docs e posts nao devem usar a sigla GA para PBIP/TMDL.

Reproduzir a validacao (com `FazendaModelo.pbip` aberto no Desktop):

```
powershell -File scripts/validacao/exportar_tabelas.ps1 -Atualizar -Saida "$env:TEMP\fazenda_tsv"
python -I scripts/validacao/validar_f2.py "$env:TEMP\fazenda_tsv"
```
