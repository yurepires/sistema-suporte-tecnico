# Guia de contribuição

Convenções de versionamento deste projeto. Valem para qualquer pessoa ou ferramenta que altere o código, inclusive o Claude Code.

| Assunto | Padrão adotado |
|---|---|
| Fluxo de trabalho | [GitHub Flow](https://docs.github.com/pt/get-started/using-github/github-flow) |
| Mensagens de commit | [Conventional Commits 1.0.0](https://www.conventionalcommits.org/pt-br/v1.0.0/) |
| Versões | [Semantic Versioning 2.0.0](https://semver.org/lang/pt-BR/) |
| Idioma | português (tipos e escopos em inglês, como manda o padrão) |

## 1. Fluxo de trabalho

A `main` sempre funciona e nunca recebe commit direto. Todo trabalho passa por uma branch curta e um pull request.

```mermaid
gitGraph
    commit id: "pre-refatoracao" tag: "pre-refatoracao"
    branch fix/2-troca-senha
    commit id: "fix(usuario): ..."
    commit id: "test(usuario): ..."
    checkout main
    merge fix/2-troca-senha id: "squash #30"
    branch fix/4-dono-do-registro
    commit id: "fix(chamado): ..."
    checkout main
    merge fix/4-dono-do-registro id: "squash #31"
```

```bash
# 1. Partir da main atualizada
git switch main
git pull

# 2. Criar a branch da issue
git switch -c fix/2-troca-senha-outro-usuario

# 3. Trabalhar em commits pequenos
git add -p
git commit

# 4. Enviar e abrir o PR
git push -u origin fix/2-troca-senha-outro-usuario
gh pr create --fill   # ou pelo site do GitHub

# 5. Depois do merge, limpar
git switch main
git pull
git branch -d fix/2-troca-senha-outro-usuario
```

Se a `main` andar enquanto a branch está aberta, atualize com `git rebase main` e envie com `git push --force-with-lease`. Nunca use `--force` na `main`.

## 2. Branches

**Formato:** `<tipo>/<número-da-issue>-<descrição-curta>`

- Letras minúsculas, palavras separadas por hífen, sem acentos.
- O número é o da issue no GitHub, não o do item no `ISSUES.MD` (item 01 = `#2`).
- Uma branch resolve uma issue.
- Tipos iguais aos dos commits (seção 3).

| Exemplo | Para |
|---|---|
| `fix/2-troca-senha-outro-usuario` | corrigir a issue #2 |
| `chore/5-segredos-em-env` | mover segredos para variáveis de ambiente |
| `refactor/21-import-circular-models` | reorganizar os models |
| `test/28-testes-controllers` | criar a suíte de testes |
| `docs/22-readme` | escrever o README |

## 3. Commits

```text
<tipo>(<escopo>): <descrição>

<corpo: o que mudou e por quê>

<rodapé: Refs: #2 | BREAKING CHANGE: ...>
```

### Tipos

| Tipo | Quando usar | Efeito na versão |
|---|---|---|
| `feat` | nova funcionalidade | minor |
| `fix` | correção de bug | patch |
| `refactor` | mudança de código sem alterar comportamento | nenhum |
| `test` | adicionar ou corrigir testes | nenhum |
| `docs` | só documentação | nenhum |
| `chore` | configuração, dependências, scripts | nenhum |
| `ci` | GitHub Actions e automação | nenhum |
| `perf` | melhoria de desempenho | patch |
| `style` | formatação, sem mudança de lógica | nenhum |

Uma mudança que quebra compatibilidade leva `!` após o tipo e `BREAKING CHANGE:` no rodapé. Ela gera versão **major**.

### Escopos

`auth`, `usuario`, `pessoa`, `tecnico`, `chamado`, `atendimento`, `feedback`, `admin`, `db`, `views`, `config`, `deps`. O escopo é opcional quando a mudança atinge o projeto todo.

### Regras

- **Descrição:** no imperativo ("corrigir", não "corrigido" ou "corrigindo"), minúscula, sem ponto final, até 72 caracteres.
- **Corpo:** explica o porquê; o diff já mostra o como.
- **Tamanho:** um commit é uma mudança lógica. Se a descrição precisa de "e", provavelmente são dois commits.
- **Estado:** todo commit deve deixar o projeto funcionando.
- **Nunca:** mensagens como "ajustes", "wip", "update" ou "teste".

### Exemplos

```text
fix(usuario): usar usuário da sessão na troca de senha

O id vinha de um campo oculto do formulário, o que permitia trocar
a senha de qualquer conta, inclusive a do admin.

Refs: #2
```

```text
feat(auth)!: exigir senha atual para trocar a senha

BREAKING CHANGE: o formulário de troca de senha passa a exigir o
campo senhaAtual.
Refs: #2
```

```text
refactor(db): centralizar associações em models/index.js
chore(config): ler segredos de variáveis de ambiente
test(feedback): cobrir cálculo da média de avaliação
docs: adicionar instruções de instalação ao README
```

## 4. Pull requests

- **Título:** segue o formato de commit. Ele vira a mensagem do commit na `main` (squash merge).
- **Escopo:** um PR por issue. Prefira menos de 400 linhas alteradas; acima disso, divida.
- **Descrição:** preenchida pelo modelo em `.github/pull_request_template.md`, com `Closes #<número>` para fechar a issue no merge.
- **Rascunho:** abra como *draft* enquanto não estiver pronto.
- **Merge:** só com a checklist completa, por **Squash and merge**, apagando a branch em seguida.
- **ISSUES.MD:** marque `[x]` na issue resolvida, no mesmo PR.

## 5. Versões

O `package.json` está em `1.0.0`, que corresponde à tag `pre-refatoracao`.

| Mudança | Exemplo de versão |
|---|---|
| Correções sem quebra | `1.0.1`, `1.0.2` |
| Funcionalidades novas | `1.1.0` |
| Mudança incompatível (rotas GET viram POST, `.env` obrigatório) | `2.0.0` |

Para publicar uma versão, crie a tag anotada na `main` e envie:

```bash
git tag -a v2.0.0 -m "v2.0.0"
git push origin v2.0.0
```

Em seguida, publique a release no GitHub com as notas geradas a partir dos PRs.

## 6. Configuração do GitHub (fazer uma vez)

1. **Marcar o ponto de partida:**
   ```bash
   git tag -a pre-refatoracao 3ad1c1e -m "Estado antes da refatoração"
   git push origin pre-refatoracao
   ```
2. **Issues:** ✅ já criadas. Os 27 itens do `ISSUES.MD` são as issues `#2` a `#28`, com etiquetas `gravidade: crítica`, `alta`, `média` e `baixa`. A `#1` é um PR antigo.
3. **Proteger a `main`** (Settings → Rules → Rulesets): exigir pull request antes do merge e bloquear force push. Quando houver CI, exigir também os checks.
4. **Ajustar o merge** (Settings → General → Pull Requests): deixar só **Allow squash merging**, com a mensagem padrão a partir do título do PR, e marcar **Automatically delete head branches**.
