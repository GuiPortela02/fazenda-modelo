# Publicacao no GitHub (rascunho, nada foi publicado)

Este arquivo so prepara a publicacao. O repositorio continua **local**, sem remoto.

## Sugestoes

- **Nome do repositorio:** `fazenda-modelo`
- **Visibilidade:** publico
- **Descricao curta (GitHub):** Projeto aberto de custos agricolas em Power BI (PBIP/TMDL): dados ficticios, Power Query, modelo em estrela, DAX e relatorio para a diretoria.
- **Topics (8):** `power-bi`, `dax`, `power-query`, `pbip`, `tmdl`, `agronegocio`, `data-modeling`, `portfolio`
- **Licencas:** MIT (codigo) e CC BY 4.0 (dados e docs), explicadas no README. O GitHub mostra so uma licenca na lateral; nao e problema.
- **Autoria:** todos os commits estao em nome de Guilherme Portela, com o e-mail noreply do GitHub (`119377580+GuiPortela02@users.noreply.github.com`), para nao expor o e-mail pessoal.

## Checklist para publicar (feito por voce)

1. Ajuste no GitHub: *Settings > Emails* com **Keep my email addresses private** e **Block command line pushes that expose my email** ligados.
2. Crie o repositorio vazio em github.com/new (`fazenda-modelo`, publico, **sem** README, .gitignore ou licenca, porque o repo local ja tem os seus).
3. No terminal, dentro da pasta do repositorio:

```powershell
git remote add origin https://github.com/GuiPortela02/fazenda-modelo.git
git branch -M main
git push -u origin main
```

4. Cole a descricao curta e os topics (*About > engrenagem*).
5. Abra a pagina do repositorio e confira:
   - o README renderiza, com as 5 imagens de `docs/prints/`;
   - as tabelas e os links relativos para `docs/` abrem;
   - a lista de commits mostra so "Guilherme Portela".
6. Teste de outra pasta: `git clone` do repo novo, ajuste `pPastaDados` e abra o `FazendaModelo.pbip`.
7. Opcional: fixe o repositorio no seu perfil e crie a release `v1.0`.

## Antes do push (ja verificado na F6)

- Nenhum caminho pessoal, e-mail, token ou nome de empregador nos arquivos versionados.
- Cache e configuracao local do Desktop ficam fora (`.pbi/`, `*.abf`, `*.pbix`).
- Maior arquivo: 1,4 MB (limite combinado: 50 MB).
- Dados 100% ficticios, exceto o diesel da ANP (fonte e data de acesso em `docs/premissas.md`).
