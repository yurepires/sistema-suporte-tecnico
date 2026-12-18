# Estrutura inicial: sistema-suporte-tecnico

Retrato do projeto **antes da refatoração**, para comparação posterior. Descreve como o código está, não como deveria ser. As falhas estão em [ISSUES.MD](./ISSUES.MD).

| Item | Valor |
|---|---|
| Data do levantamento | 17/12/2026 |
| Branch e commit | `main`, `3ad1c1e9a3269c1e52f1aa6cce4f3a38fffb2b20` |
| Autores (`integrantes.txt`) | Yure Gabriel Vasconcelos Pires, Carlos William Rocha Almeida, Vitor Augusto Lima Sampaio |

> Para marcar este ponto no Git: `git tag pre-refatoracao 3ad1c1e`. Depois, `git diff pre-refatoracao --stat` mostra tudo o que mudou.

## 1. Visão geral

Sistema web de suporte técnico. Clientes abrem chamados, técnicos os atendem e os clientes avaliam o atendimento. Administradores gerenciam os cadastros.

- **Arquitetura:** monólito MVC, com páginas geradas no servidor.
- **Linguagem:** JavaScript com ES Modules (`"type": "module"`).
- **Entrada:** `index.js`, porta fixa 8090.
- **Banco:** MySQL local, banco `suporte-tecnico`.

```mermaid
flowchart LR
    N[Navegador] --> I[index.js<br/>sessão, passport, flash]
    I --> R[routes]
    R --> G[config/rules.js<br/>permissão por tipo]
    G --> C[controllers<br/>regras de negócio]
    C --> M[models<br/>Sequelize]
    M --> B[(MySQL)]
    C --> V[views<br/>Handlebars]
    V --> N
```

Não existe camada de serviço: regras de negócio, acesso a dados e resposta HTTP ficam juntos nos controllers.

## 2. Estrutura de pastas

```text
sistema-suporte-tecnico/
├── index.js                 configuração do servidor e rota "/"
├── package.json
├── integrantes.txt
├── config/
│   ├── auth.js              estratégia de login do Passport
│   ├── banco.js             conexão com o MySQL
│   └── rules.js             logado, usuarioLogado, tecnicoLogado, adminLogado
├── controllers/             Admin, Atendimento, Chamado, Feedback, Pessoa, Tecnico, Usuario
├── models/                  Atendimento, Chamado, Feedback, Pessoa, Tecnico, Usuario
│   └── gerarBancos.js       cria as tabelas (execução manual)
├── routes/                  admin, atendimento, chamado, feedback, pessoa, tecnico, usuario
├── views/
│   ├── layouts/             main, login
│   ├── partials/            msg, navbar, navlogin
│   └── admin/ atendimentos/ chamados/ feedback/ pessoa/ tecnico/ usuario/
└── public/
    ├── css/                 styles.css (próprio), Bootstrap e all.css (terceiros)
    ├── js/                  script.js (próprio) e Bootstrap (terceiros)
    └── img/                 carlos.ico
```

## 3. Entidades e relacionamentos

```mermaid
erDiagram
    pessoas |o--o{ usuarios : "pessoa_id"
    usuarios |o--o{ tecnicos : "usuario_id"
    usuarios |o--o{ chamados : "cliente_id"
    chamados |o--o{ atendimentos : "chamado_id"
    tecnicos |o--o{ atendimentos : "tecnico_id"
    usuarios |o--o{ feedbacks : "cliente_id"
    atendimentos |o--o{ feedbacks : "atendimento_id"
    tecnicos |o--o{ feedbacks : "tecnico_id"

    pessoas {
        int id PK
        varchar nome
        varchar cpf UK
        varchar telefone
        int status
    }
    usuarios {
        int id PK
        varchar email UK
        varchar senha
        int tipo
        int status
        int pessoa_id FK
    }
    tecnicos {
        int id PK
        varchar nome
        varchar disponibilidade
        float avaliacao
        int qtdAtendimentos
        int status
        int usuario_id FK
    }
    chamados {
        int id PK
        varchar titulo
        varchar descricao
        varchar status
        int cliente_id FK
    }
    atendimentos {
        int id PK
        varchar resumo
        varchar status
        int chamado_id FK
        int tecnico_id FK
    }
    feedbacks {
        int id PK
        varchar titulo
        varchar descricao
        float nota
        int cliente_id FK
        int atendimento_id FK
        int tecnico_id FK
    }
```

O diagrama mostra o que o **banco permite**. Em três casos, a intenção do código é mais restrita:

| Relação | Intenção do código | O que o banco permite |
|---|---|---|
| Pessoa e Usuário | 1 para 1 | 1 para muitos |
| Usuário e Técnico | 1 para 0 ou 1 | 1 para muitos |
| Atendimento e Feedback | 1 para 0 ou 1 | 1 para muitos |

Um chamado pode ter vários atendimentos: quando um é cancelado, o chamado volta à fila e gera outro.

### Chaves estrangeiras

| Tabela | Coluna | Referência | Ao excluir o registro pai | Apelido no Sequelize |
|---|---|---|---|---|
| `usuarios` | `pessoa_id` | `pessoas` | CASCADE | `pessoa` |
| `tecnicos` | `usuario_id` | `usuarios` | SET NULL* | `usuario` |
| `chamados` | `cliente_id` | `usuarios` | SET NULL* | `cliente` |
| `atendimentos` | `chamado_id` | `chamados` | CASCADE | `chamado` |
| `atendimentos` | `tecnico_id` | `tecnicos` | SET NULL* | `tecnico` |
| `feedbacks` | `cliente_id` | `usuarios` | SET NULL* | `usuario` |
| `feedbacks` | `atendimento_id` | `atendimentos` | CASCADE | `atendimento` |
| `feedbacks` | `tecnico_id` | `tecnicos` | CASCADE | `tecnico` |

\* Não definido no código; é o padrão do Sequelize para chave opcional.

- Só há associações `belongsTo`, sem `hasMany` ou `hasOne`, e nenhuma consulta usa `include`.
- Todas as chaves estrangeiras aceitam nulo.
- O Sequelize adiciona `createdAt` e `updatedAt` a todas as tabelas.

### Campos

| Tabela | Campos e tamanhos | Restrições além do `id` |
|---|---|---|
| `pessoas` | nome (100), cpf (15), telefone (16), status (int) | cpf único e obrigatório |
| `usuarios` | email (100), senha (150, hash bcrypt), tipo (int), status (int) | email único |
| `tecnicos` | nome (100), disponibilidade (20), avaliacao (float), qtdAtendimentos (int), status (int) | nenhuma |
| `chamados` | titulo (150), descricao (300), status (20) | nenhuma |
| `atendimentos` | resumo (200), status (20) | nenhuma |
| `feedbacks` | titulo (100), descricao (300), nota (float) | nenhuma |

### Valores fixos no código

| Campo | Valores |
|---|---|
| `usuarios.tipo` | 0 = cliente, 1 = admin, 2 = técnico |
| `status` em pessoas, usuários e técnicos | 1 = ativo, 0 = excluído |
| `chamados.status` | Pendente, Em andamento, Concluído, Excluído |
| `atendimentos.status` | Em andamento, Concluído, Cancelado |
| `tecnicos.disponibilidade` | Disponível, Ocupado |

A exclusão é lógica (muda o `status`), exceto em feedbacks, que são apagados do banco.

## 4. Fluxo principal

Ciclo **pretendido** de um chamado. O código não impede transições fora dele (item 12 do `ISSUES.MD`, issue #13).

```mermaid
stateDiagram-v2
    state "Pendente" as P
    state "Em andamento" as E
    state "Concluído" as C
    state "Excluído" as X
    [*] --> P: cliente abre
    P --> E: técnico atende
    E --> P: atendimento cancelado
    E --> C: técnico conclui
    P --> X: excluído
    E --> X: excluído
    C --> X: excluído
```

| Ação | Chamado | Atendimento | Técnico |
|---|---|---|---|
| Atender | Em andamento | criado, Em andamento | Ocupado |
| Concluir | Concluído | Concluído, com resumo | Disponível, contador +1 |
| Cancelar | Pendente | Cancelado | Disponível |
| Avaliar | sem mudança | sem mudança | `avaliacao` recalculada |

## 5. Rotas

46 rotas: 45 nos arquivos de `routes/` e a `/` em `index.js`.

**Acesso:** Público = sem login; Logado = qualquer tipo; Cliente = cliente ou admin; Técnico = técnico ou admin; Admin = só admin.

| Método | Rota | Acesso | Ação |
|---|---|---|---|
| GET | `/` | Logado | painel conforme o tipo |
| GET | `/usuario/login` | Público | tela de login |
| POST | `/usuario/login` | Público | `Usuario.login` |
| GET, POST | `/usuario/editar` | Logado | `Usuario.editar`, `salvar` (senha) |
| GET | `/usuario/logout` ⚠ | Logado | `Usuario.logout` |
| GET | `/usuario/excluir/:id` ⚠ | Admin | `Usuario.excluir` |
| GET, POST | `/pessoa/cadastro` | Público | tela, `Pessoa.cadastrar` |
| GET, POST | `/pessoa/editar` | Logado | `Pessoa.editar`, `salvar` |
| GET | `/pessoa/editar/:id` | Admin | `Pessoa.editar` |
| GET | `/pessoa/excluir` ⚠ | Logado | `Pessoa.excluir` |
| GET | `/pessoa/excluir/:id` ⚠ | Admin | `Pessoa.excluir` |
| GET, POST | `/tecnico/cadastro` | Admin | tela, `Tecnico.cadastrar` |
| GET, POST | `/tecnico/editar` | Técnico | `Tecnico.editar`, `salvar` |
| GET | `/tecnico/editar/:id` | Admin | `Tecnico.editar` |
| GET | `/tecnico/excluir/:id` ⚠ | Admin | `Tecnico.excluir` |
| GET | `/chamados/meuschamados` | Cliente | `Chamado.usuarioChamados` |
| GET, POST | `/chamados/cadastro` | Cliente | `Chamado.formCadastro`, `cadastrar` |
| GET | `/chamados/editar/:id` | Cliente | `Chamado.editar` |
| POST | `/chamados/editar` | Cliente | `Chamado.salvar` |
| GET | `/chamados/excluir/:id` ⚠ | Cliente | `Chamado.excluir` |
| GET | `/atendimentos` | Técnico | `Atendimento.chamadosPendentes` |
| POST | `/atendimentos/cadastro` | Técnico | `Atendimento.cadastrar` |
| GET | `/atendimentos/em-andamento` | Técnico | `Atendimento.atendimentoEmAndamento` |
| POST | `/atendimentos/concluir` | Técnico | `Atendimento.concluir` |
| GET | `/atendimentos/concluidos` | Técnico | `Atendimento.atendimentosConcluidos` |
| GET | `/atendimentos/editar/:id` | Técnico (admin é barrado no controller) | `Atendimento.editar` |
| POST | `/atendimentos/editar` | Técnico | `Atendimento.salvar` |
| GET | `/atendimentos/cancelar/:id` ⚠ | Técnico | `Atendimento.cancelar` |
| GET | `/feedback` | Cliente | `Feedback.chamadosConcluidos` |
| POST | `/feedback/novo` | Cliente | `Feedback.novoFeedback` |
| GET | `/feedback/meusfeedbacks` | Cliente | `Feedback.meusFeedbacks` |
| GET | `/feedback/editar/:id` | Cliente | `Feedback.editar` |
| POST | `/feedback/editar` | Cliente | `Feedback.salvar` |
| GET | `/feedback/excluir/:id` ⚠ | Cliente | `Feedback.excluir` |
| GET | `/admin/pessoas`, `/usuarios`, `/tecnicos`, `/chamados`, `/atendimentos`, `/feedbacks` | Admin | `Admin.listar...` (6 rotas) |

⚠ = rota GET que altera dados ou a sessão (8 no total).

## 6. Bibliotecas

Requer **Node 20 ou superior**, exigência do `express-handlebars` 8. O `package.json` não declara isso.

| Biblioteca | `package.json` | Instalada (lock) | Uso |
|---|---|---|---|
| express | ^4.21.2 | 4.21.2 | servidor e rotas |
| body-parser | ^1.20.3 | 1.20.3 | leitura de formulários e JSON |
| express-handlebars | ^8.0.1 | 8.0.1 | motor de páginas |
| handlebars | ^4.7.8 | 4.7.8 | base do motor de páginas |
| @handlebars/allow-prototype-access | ^1.0.5 | 1.0.5 | permite usar objetos do Sequelize nas telas |
| sequelize | ^6.37.5 | 6.37.5 | ORM |
| mysql2 | ^3.12.0 | 3.12.0 | driver do MySQL |
| passport | ^0.7.0 | 0.7.0 | autenticação |
| passport-local | ^1.0.0 | 1.0.0 | login por e-mail e senha |
| express-session | ^1.18.1 | 1.18.1 | sessões, guardadas em memória |
| connect-flash | ^0.1.1 | 0.1.1 | mensagens entre páginas |
| bcrypt | ^5.1.1 | 5.1.1 | hash de senhas (custo 10) |

- **Front-end:** Bootstrap (arquivos locais em `public`) e Bootstrap Icons 1.11.1 (CDN jsDelivr).
- **Desenvolvimento:** nenhuma `devDependency`.

## 7. Configuração e execução

| Item | Situação atual |
|---|---|
| Variáveis de ambiente | nenhuma; porta, banco e segredo da sessão estão no código |
| Criação do banco | manual no MySQL |
| Criação das tabelas | `node models/gerarBancos.js` |
| Iniciar | `node index.js` (não há script `start`) |
| Primeiro admin | alterar `usuarios.tipo` para 1 direto no banco |
| Migrations, seeds, Docker, CI, README | não existem |

## 8. Comparação antes e depois

Preencha a última coluna ao final da refatoração.

### Tamanho

| Métrica | Antes | Depois |
|---|---|---|
| `index.js` (linhas) | 100 | |
| `config` (arquivos / linhas) | 3 / 110 | |
| `controllers` (arquivos / linhas) | 7 / 954 | |
| Maior controller | `AtendimentoController.js`, 204 linhas | |
| `models` (arquivos / linhas) | 7 / 214 | |
| `routes` (arquivos / linhas) | 7 / 128 | |
| `views` (arquivos / linhas) | 30 / 1.940 | |
| `script.js` / `styles.css` (linhas) | 33 / 341 | |
| Dependências diretas / total no lock | 12 / 222 | |

### Qualidade e segurança

| Métrica | Antes | Depois |
|---|---|---|
| Issues abertas (críticas / altas / médias / baixas) | 27 (4 / 12 / 8 / 3) | |
| Testes automatizados | 0 | |
| Tratamentos de erro (`try` ou `.catch`) | 2 | |
| Middleware central de erros | não | |
| Operações com transação | 0 | |
| Consultas com `include` | 0 | |
| Validação de dados no servidor | só CPF duplicado, e-mail duplicado (técnico) e senhas iguais (troca de senha) | |
| Verificação de dono do registro | não | |
| Rotas GET que alteram dados ou sessão | 8 | |
| Proteção CSRF | não | |
| Segredos no código | sim | |
| Camada de serviço | não | |
| README, lint e CI | não | |

Para recontar as linhas de uma pasta no Git Bash: `find controllers -type f -exec cat {} + | wc -l` (pode variar em poucas linhas conforme o fim de cada arquivo).
