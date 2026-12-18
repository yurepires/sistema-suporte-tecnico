# CLAUDE.md

Sistema de suporte técnico: Node 20, Express 4, Sequelize 6 com MySQL, Handlebars e Passport. Projeto em refatoração.

- `ESTRUTURA_INICIAL.md`: arquitetura, entidades e rotas antes da refatoração.
- `ISSUES.MD`: falhas conhecidas. Cada item mostra entre parênteses o número da issue no GitHub (item 01 = `#2`). Use sempre o número do GitHub em branches, commits e PRs.
- `CONTRIBUTING.md`: convenções completas de versionamento. **Siga-as sempre.**

## Versionamento (obrigatório)

- **Nunca** commitar direto na `main`. Antes de começar uma tarefa:
  `git switch main && git pull && git switch -c <tipo>/<número>-<descrição>`
- Uma branch e um PR por issue. Se a tarefa não tiver issue, pergunte antes de criar a branch.
- Commits em Conventional Commits, em português, descrição no imperativo:
  `fix(usuario): usar usuário da sessão na troca de senha`. Um commit por mudança lógica, sempre com o projeto funcionando.
- Nunca usar `git push --force` na `main`. Na própria branch, só `--force-with-lease`.
- Nunca commitar `.env`, `node_modules` ou segredos.
- Ao terminar: rodar os testes, marcar `[x]` no `ISSUES.MD`, enviar a branch e abrir o PR com
  `gh pr create`, título no formato de commit e corpo pelo modelo `.github/pull_request_template.md`, com `Closes #<número>`.
- **Não fazer merge** do PR. O merge é feito por mim, após revisão.
