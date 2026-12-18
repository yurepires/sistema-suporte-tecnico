# Falhas conhecidas: sistema-suporte-tecnico

Análise feita em 17/12/2026 sobre todo o código próprio do projeto (`index.js`, `config`, `controllers`, `models`, `routes`, `views`, `public/js/script.js`).

**Como foi verificado**

- **[Testado]**: reproduzido executando os controllers ou models reais com um banco simulado em memória.
- **[Leitura]**: identificado lendo o código, sem execução.
- **Numeração:** cada item tem a issue correspondente no GitHub entre parênteses. O item 01 é a `#2`, porque a `#1` é um PR antigo. Branches, commits e PRs usam sempre o número do GitHub.
- Não foram feitos: teste no navegador, teste com MySQL real, `npm audit` e análise do histórico do Git.

## Resumo

| Gravidade | Quantidade | Itens | Issues no GitHub |
|---|---|---|---|
| Crítica | 4 | 01 a 04 | #2 a #5 |
| Alta | 12 | 05 a 16 | #6 a #17 |
| Média | 8 | 17 a 24 | #18 a #25 |
| Baixa | 3 | 25 a 27 | #26 a #28 |

**Ordem sugerida:** 01, 03 e 02 primeiro (poucas linhas, maior risco), depois 04, e então as altas. Escreva testes (27) antes de refatorar as regras de atendimento e feedback (10 a 13).

---

## Críticas

### [ ] 01. Qualquer usuário logado troca a senha de qualquer conta (#2)
- **Onde:** `controllers/UsuarioController.js:32-36`, `views/usuario/editar.handlebars:40`
- **Problema:** o `id` da conta vem de um campo oculto do formulário. Basta alterá-lo para `1` para trocar a senha de outra pessoa, inclusive do admin. A senha atual também não é pedida. **[Testado]**
- **Correção:** usar `req.user.id`, remover o campo oculto e exigir a senha atual.

### [ ] 02. Erros não tratados derrubam o servidor, até sem login (#3)
- **Onde:** todos os controllers, `index.js:63`, `config/auth.js:9-42`
- **Problema:** o Express 4 não captura erros de funções `async`, e quase nenhuma tem `try/catch`. No Node 15 ou superior, uma promise rejeitada sem tratamento encerra o processo.
- **Como reproduzir:** enviar `POST /pessoa/cadastro` com o corpo vazio, sem estar logado. O controller rejeita a promise. **[Testado]**
- **Outros gatilhos:** abrir ou excluir um ID inexistente, editar o CPF para um já cadastrado, banco fora do ar.
- **Correção:** encaminhar os erros para um middleware central (wrapper `asyncHandler` ou Express 5), criar páginas 404 e 500, e tratar registro não encontrado em cada ação.

### [ ] 03. Usuários acessam e alteram registros de outros (#4)
- **Problema:** as rotas conferem o tipo de usuário, mas não se o registro pertence a ele. Basta trocar o ID. **[Testado]** para pessoa (salvar) e chamado (excluir); os demais por **[Leitura]**.

| Ação sem verificação de dono | Onde |
|---|---|
| Editar nome, CPF e telefone de qualquer pessoa | `PessoaController.js:75-85` |
| Ver, editar e excluir qualquer chamado | `ChamadoController.js:57-126` |
| Ver, editar e excluir qualquer feedback | `FeedbackController.js:94-163` |
| Ver, editar, concluir e cancelar atendimento de outro técnico | `AtendimentoController.js:100-201` |
| Editar os dados de outro técnico | `TecnicoController.js:114-140` |

- **Correção:** incluir o dono na busca (ex.: `where: { id, cliente_id: req.user.id }`), com exceção explícita para o admin.

### [ ] 04. Segredos gravados no código (#5)
- **Onde:** `index.js:42` (segredo da sessão), `config/banco.js:3-6` (usuário `root` com senha vazia)
- **Problema:** quem lê o repositório conhece o segredo que assina os cookies de sessão. O sistema também acessa o banco com permissão total. **[Leitura]**
- **Correção:** mover para variáveis de ambiente, adicionar `.env` ao `.gitignore`, fornecer um `.env.example` e criar um usuário de banco restrito. **Gerar um segredo novo**, pois o atual continua no histórico do Git.

---

## Altas

### [ ] 05. Cadastro com e-mail repetido trava e inutiliza o CPF (#6)
- **Onde:** `controllers/PessoaController.js:26-48`
- **Problema:** a pessoa é gravada antes do usuário. Se o e-mail já existe, a página fica carregando sem resposta e sobra uma pessoa sem usuário. Ao tentar de novo com outro e-mail, aparece "CPF já está cadastrado". **[Testado]**
- **Correção:** verificar o e-mail antes, criar ambos em uma transação e sempre responder no `catch`.

### [ ] 06. Editar e excluir em "Meus Feedbacks" não funcionam (#7)
- **Onde:** `views/feedback/meusfeedbacks.handlebars:39,42,50-51,55,63`
- **Problema:** a tela usa `{{id}}`, mas o dado está em `{{feedback.id}}`. "Editar" leva a uma página 404. "Excluir" chama `/feedback/excluir/undefined`, que gera o erro não tratado da issue 02. Ou seja, **um clique normal do cliente pode derrubar o servidor**. Erro do controller **[Testado]**; tela **[Leitura]**.
- **Correção:** trocar por `{{feedback.id}}` em todas as ocorrências.

### [ ] 07. Texto longo gera erro não tratado (#8)
- **Onde:** formulários de chamado, atendimento e feedback; limites em `models/Chamado.js:13,16`, `models/Atendimento.js:12`, `models/Feedback.js:13,16`
- **Problema:** o banco aceita até 300 caracteres na descrição e 200 no resumo, mas nenhum campo tem `maxlength` nem validação no servidor. Com o MySQL em modo estrito (padrão), o banco recusa o texto e ocorre a issue 02. **[Leitura]**
- **Correção:** validar o tamanho no servidor, adicionar `maxlength` e avaliar `TEXT` para as descrições.

### [ ] 08. Exclusões por GET e formulários sem proteção CSRF (#9)
- **Onde:** `routes/*.js` (todas as rotas `/excluir`, `/cancelar` e `/logout`), `public/js/script.js`
- **Problema:** um link malicioso aberto por um admin logado, como `/pessoa/excluir/5`, já executa a exclusão. Os formulários POST também não têm token. **[Leitura]**
- **Correção:** usar POST ou DELETE nessas ações, adicionar token CSRF e definir `sameSite` no cookie.

### [ ] 09. Conta excluída continua com acesso (#10)
- **Onde:** `config/auth.js:38-42`, `controllers/PessoaController.js:125-142`
- **Problema:** o `status` só é conferido no login. Quem já estava logado continua usando o sistema após ser excluído. A autoexclusão também não encerra a sessão. **[Leitura]**
- **Correção:** retornar `done(null, false)` em `deserializeUser` quando `status` for 0 e chamar `req.logout` na autoexclusão.

### [ ] 10. Feedback aceita dados forjados e repetidos (#11)
- **Onde:** `controllers/FeedbackController.js:70-92`
- **Problema:** `nota`, `atendimento_id` e `tecnico_id` vêm do formulário sem conferência. É possível avaliar atendimento de outro cliente, enviar nota fora de 0 a 5 e avaliar o mesmo atendimento várias vezes. Avaliação repetida **[Testado]**; demais **[Leitura]**.
- **Correção:** buscar o atendimento pelo ID, conferir se está concluído e é do cliente, obter o técnico a partir dele, validar a nota e criar índice único em `atendimento_id`.

### [ ] 11. Média de avaliação do técnico está errada (#12)
- **Onde:** `controllers/FeedbackController.js:85,111-124,147`
- **Problema:** o cálculo divide sempre por 2 e usa a quantidade de atendimentos, não a de avaliações. **[Testado]** com um técnico com 2 atendimentos:

| Ação | Média obtida | Média correta |
|---|---|---|
| Recebe nota 5 | 2,5 | 5 |
| Recebe nota 1 | 1,75 | 3 |
| Nota 5 é excluída | **-1,5** | 1 |

- **Correção:** recalcular com `AVG(nota)` a partir da tabela de feedbacks a cada mudança e corrigir os valores já gravados.

### [ ] 12. Atendimentos aceitam mudanças de situação inválidas (#13)
- **Onde:** `controllers/AtendimentoController.js:17-65,100-126,172-201`
- **Problemas:**
  - Chamado "Concluído" pode ser atendido de novo, porque só "Em andamento" é bloqueado. O mesmo vale para "Excluído". **[Testado]** com concluído.
  - Concluir o mesmo atendimento duas vezes soma 2 no contador do técnico. **[Testado]**
  - Cancelar um atendimento já concluído reabre o chamado. **[Leitura]**
- **Correção:** permitir apenas Pendente → Em andamento → Concluído ou Cancelado, conferindo a situação atual antes de cada mudança.

### [ ] 13. Excluir chamado deixa dados inconsistentes (#14)
- **Onde:** `controllers/ChamadoController.js:86-126`
- **Problemas:**
  - Só o primeiro atendimento encontrado é cancelado. Se o chamado foi cancelado e reatendido, o atendimento ativo permanece e o técnico segue "Ocupado". **[Testado]**
  - Excluir um chamado concluído muda o atendimento histórico para "Cancelado" e libera o técnico mesmo que ele esteja em outro atendimento. **[Leitura]**
  - Excluir um chamado já excluído deixa a página sem resposta. **[Testado]**
- **Correção:** cancelar apenas o atendimento "Em andamento", impedir a exclusão de concluídos e responder em todos os casos.

### [ ] 14. Admin gera erro nas telas de atendimento (#15)
- **Onde:** `config/rules.js:24`, `controllers/AtendimentoController.js:25,78,139`, `controllers/TecnicoController.js:96`
- **Problema:** a regra `tecnicoLogado` libera o admin, mas ele não tem registro de técnico. Abrir `/atendimentos/em-andamento` gera erro não tratado **[Testado]**. `/atendimentos/concluidos`, `/tecnico/editar` e iniciar atendimento têm a mesma falha **[Leitura]**.
- **Correção:** restringir essas rotas a técnicos ou tratar a ausência do registro.

### [ ] 15. Operações em várias tabelas sem transação (#16)
- **Onde:** `AtendimentoController.js:48-64,104-125`, `TecnicoController.js:38-75,120-139`, `PessoaController.js:116-142`
- **Problema:** várias atualizações rodam sem `await` e sem transação. Se uma falha, as outras permanecem. Dois técnicos também podem assumir o mesmo chamado ao mesmo tempo. **[Leitura]**
- **Correção:** usar `sequelize.transaction` com `await` e assumir o chamado com atualização condicional (`where: { id, status: 'Pendente' }`), conferindo as linhas afetadas.

### [ ] 16. Exclusão de contas é inconsistente (#17)
- **Onde:** `UsuarioController.js:42-59`, `TecnicoController.js:142-168`, `PessoaController.js:96-143`
- **Problemas [Leitura]:**
  - Excluir um técnico em atendimento deixa o chamado "Em andamento" sem responsável ativo.
  - Excluir por "Usuários" desativa só o login; pessoa e técnico continuam ativos.
  - Chamados pendentes de um cliente excluído continuam na fila.
  - O admin pode excluir a si mesmo, mesmo sendo o único.
  - Não há reativação, e o CPF excluído não pode ser recadastrado.
- **Correção:** concentrar a exclusão em uma única função com regras para os chamados abertos e proteção do último admin.

---

## Médias

### [ ] 17. Validação existe apenas no navegador (#18)
- **Onde:** `PessoaController.js:8-49,75-94`, `TecnicoController.js:8-76,114-140`, `UsuarioController.js:22-40`
- **Problema:** o servidor não confere campos obrigatórios, formato de e-mail, CPF ou senha mínima. `confirmarSenha` nunca é comparada nos cadastros: quem digita senhas diferentes é cadastrado sem aviso. O CPF não tem os dígitos verificadores conferidos. **[Leitura]**
- **Correção:** validar no servidor com uma biblioteca (`zod`, `express-validator`).

### [ ] 18. Links e redirecionamentos para páginas inexistentes (#19)
**[Leitura]**, comparando as telas com as rotas registradas:

| Onde | Destino quebrado | Destino provável |
|---|---|---|
| `views/atendimentos/index.handlebars:54` | `/tecnicos/dashboard` | `/` |
| `views/feedback/editar.handlebars:58` | `/clientes/meusfeedbacks` | `/feedback/meusfeedbacks` |
| `views/feedback/meusfeedbacks.handlebars:77` | `/feedbacks` | `/feedback` |
| `views/admin/atendimentos.handlebars:38` | `/chamados/visualizar/:id` | tela a criar |
| `views/admin/atendimentos.handlebars:46` | `/tecnicos/visualizar/:id` | tela a criar |
| `views/layouts/main.handlebars:18` | `/public/js/bootstrap.bundle.js` | remover (já carregado na linha 19) |
| `AtendimentoController.js:178` | `/atendimentos/pendentes` | `/atendimentos` |

### [ ] 19. Login e sessão pouco protegidos (#20)
- **Onde:** `config/auth.js:16-28`, `index.js:41-45`
- **Problema [Leitura]:** não há limite de tentativas de login; as mensagens revelam se o e-mail existe; as sessões ficam na memória (somem ao reiniciar e não servem para produção); o cookie não define `secure`, `sameSite` nem expiração; faltam cabeçalhos de segurança.
- **Correção:** `express-rate-limit`, mensagem única "E-mail ou senha inválidos", sessões em banco ou Redis, opções de cookie e `helmet`.

### [ ] 20. Importação circular entre Chamado e Atendimento (#21)
- **Onde:** `models/Chamado.js:2`, `models/Atendimento.js:2`
- **Problema:** só funciona pela ordem atual dos imports. Se `Chamado.js` for carregado primeiro, ocorre `ReferenceError: Cannot access 'Chamado' before initialization`. Uma refatoração ou um teste isolado pode ativar a falha. **[Testado]**
- **Correção:** remover o import não usado em `Chamado.js` e, depois, centralizar as associações em `models/index.js`.

### [ ] 21. Não há como instalar o projeto só pelo repositório (#22)
- **Onde:** `package.json`, `models/gerarBancos.js`, raiz do projeto
- **Problema [Leitura]:** faltam README, script `start`, instrução para criar o banco e executar `gerarBancos.js`, e forma de criar o primeiro admin (é preciso alterar o banco à mão). Porta e banco são fixos no código.
- **Correção:** README, scripts `start`, `dev` e `db:setup`, seed do admin e, de preferência, migrations.

### [ ] 22. Banco aceita registros incompletos (#23)
- **Onde:** `models/*.js`
- **Problema [Leitura]:** quase nenhum campo tem `allowNull: false`, e os status são texto livre. Há um efeito grave: um único feedback com `atendimento_id` nulo faz o `NOT IN` de `FeedbackController.js:16` não retornar nada, e **nenhum cliente consegue mais avaliar atendimentos**.
- **Correção:** tornar obrigatórios os campos e chaves, usar `ENUM` para status e trocar `NOT IN` por `NOT EXISTS`.

### [ ] 23. Listagens carregam tabelas inteiras (#24)
- **Onde:** `AdminController.js`, `FeedbackController.js:12-28,58`
- **Problema [Leitura]:** não há paginação, e o cruzamento dos dados é feito em JavaScript. A tela de feedback de um cliente carrega os atendimentos sem avaliação de todos os clientes. `listarUsuarios` também envia o hash da senha para a camada de tela sem necessidade.
- **Correção:** usar `include` (as associações já existem), filtrar no banco, paginar e selecionar apenas os campos usados.

### [ ] 24. Nome do técnico fica diferente em cada tela (#25)
- **Onde:** `TecnicoController.js:120-133`, `PessoaController.js:77-85`, `models/Tecnico.js:10`
- **Problema [Leitura]:** o nome existe em `pessoas` e em `tecnicos`, e cada edição altera apenas um deles.
- **Correção:** manter o nome só em `pessoas`.

---

## Baixas

### [ ] 25. Problemas de interface (#26)
**[Leitura]**
- A mensagem "Feedback excluído!" nunca aparece: `sucess_msg` em vez de `success_msg` (`FeedbackController.js:158`).
- O status em "Meus Chamados" tende a ficar ilegível: a etiqueta tem texto branco e nenhuma cor de fundo (`chamados/meuschamados.handlebars:23`).
- "Meus Dados" aparece sem nome, CPF e telefone na maioria das telas, pois `pessoa` só é enviada em algumas (`partials/navbar.handlebars:56-78`).
- O cadastro público mostra o menu "Minha Conta" a quem não está logado (`routes/pessoa.js:7`).
- O cliente não tem botão para excluir a própria conta: `excluirPessoa()` nunca é chamada.
- Excluir técnico ou atendimento pede confirmação duas vezes (`script.js:2,30`).
- O admin vê códigos (0, 1, 2) em vez de "Ativo", "Técnico" etc.
- O cadastro de técnico tem o título "Cadastro de Pessoa".

### [ ] 26. Código e arquivos desnecessários (#27)
**[Leitura]**
- Imports não usados: `where`, `Op`, `adminLogado`, `Atendimento`, entre outros. `AdminController.listarChamados` busca todos os técnicos sem usar.
- Tipos e status aparecem como números e textos soltos; deveriam ser constantes.
- `constraint: true` nos models não é uma opção do Sequelize (o nome é `constraints`, já ativo por padrão).
- O Bootstrap é carregado duas vezes em `layouts/main.handlebars:7,10`, e `public` guarda dezenas de variantes não usadas.
- `body-parser` é dispensável: o Express já inclui `express.urlencoded` e `express.json`.
- Comentário pendente em `AtendimentoController.js:95` e bloco antigo em `admin/pessoas.handlebars:77-104`.

### [ ] 27. Sem testes, lint ou verificação de dependências (#28)
- **Onde:** `package.json:7`
- **Problema [Leitura]:** não há testes automatizados, ESLint nem CI. O `package-lock.json` inclui pacotes transitivos marcados como sem suporte (`npmlog`, `gauge`, `inflight`, `rimraf` 3).
- **Correção:** começar por testes das issues 01, 03, 11 e 12, adicionar ESLint e GitHub Actions, e executar `npm audit`.
