# THCAR

Sistema de gestão de veículos e clientes com Node.js, Express, TypeScript, Prisma ORM e PostgreSQL.

---

## Pré-requisitos

Antes de começar, certifique-se de ter instalado:

- [Node.js](https://nodejs.org/) v18 ou superior
- [PostgreSQL](https://www.postgresql.org/download/) v14 ou superior
- [pgAdmin 4](https://www.pgadmin.org/download/) (opcional, para visualizar o banco)
- [VS Code](https://code.visualstudio.com/) (recomendado)

---

## Instalação

### 1. Clone ou baixe o projeto

```bash
git clone <url-do-repositorio>
cd Atividade01
```

Ou extraia o arquivo `.zip` na sua máquina e abra a pasta no terminal.

### 2. Instale as dependências

```bash
npm install
```

### 3. Configure o banco de dados

Crie um banco de dados no PostgreSQL. Pelo pgAdmin:

1. Abra o pgAdmin 4
2. Clique com o botão direito em **Databases** → **Create** → **Database**
3. Dê o nome `Carros` e clique em **Save**

### 4. Configure o arquivo `.env`

Na raiz do projeto, crie um arquivo chamado `.env` com o seguinte conteúdo:

```env
DATABASE_URL="postgresql://postgres:SUA_SENHA@localhost:5432/Carros"
```

> Substitua `SUA_SENHA` pela senha do seu PostgreSQL (padrão: `postgres` ou `123`).

### 5. Configure o `prisma.config.ts`

Na raiz do projeto, crie o arquivo `prisma.config.ts`:

```typescript
import 'dotenv/config'
import { defineConfig, env } from "prisma/config";

export default defineConfig({
  schema: 'prisma/schema.prisma',
  migrations: {
    path: 'prisma/migrations',
  },
  datasource: {
    url: env("DATABASE_URL"),
  },
});
```

### 6. Gere as migrações e sincronize o banco

```bash
npx prisma migrate dev --name init
npx prisma generate
```

> Esses comandos criam as tabelas `pessoa`, `carro`, `pessoa_por_carro` e `telefone` no banco de dados.

---

## Executando o projeto

### Backend (API)

```bash
npm run dev
```

A API estará disponível em: `http://localhost:3000`

### Frontend

Abra o arquivo `index.html` diretamente no navegador com duplo clique.

> **Importante:** o backend precisa estar rodando antes de abrir o frontend.

---

## Rotas da API

### Veículos

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/carros` | Lista todos os veículos |
| GET | `/carros/:id` | Busca veículo por ID |
| POST | `/carros` | Cria um novo veículo |
| PUT | `/carros/:id` | Atualiza um veículo |
| DELETE | `/carros/:id` | Remove um veículo |

### Clientes

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/pessoas` | Lista todos os clientes |
| GET | `/pessoas/:id` | Busca cliente por ID |
| POST | `/pessoas` | Cria um novo cliente |
| PUT | `/pessoas/:id` | Atualiza um cliente |
| DELETE | `/pessoas/:id` | Remove um cliente |

### Telefones

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/telefones` | Lista todos os telefones |
| GET | `/telefones/pessoa/:pessoaId` | Lista telefones de um cliente |
| POST | `/telefones` | Cadastra um telefone |
| PUT | `/telefones/:id` | Atualiza um telefone |
| DELETE | `/telefones/:id` | Remove um telefone |

### Associações

| Método | Rota | Descrição |
|--------|------|-----------|
| GET | `/associacoes` | Lista todas as associações |
| POST | `/associacoes` | Associa um cliente a um veículo |
| DELETE | `/associacoes/:id` | Remove uma associação |

---

## Estrutura do projeto

```
Atividade01/
├── prisma/
│   ├── migrations/
│   └── schema.prisma
├── src/
│   ├── controllers/
│   │   ├── carroController.ts
│   │   ├── pessoaController.ts
│   │   ├── pessoaPorCarroController.ts
│   │   └── telefoneController.ts
│   ├── routes/
│   │   ├── carroRoutes.ts
│   │   ├── pessoaRoutes.ts
│   │   ├── pessoaPorCarroRoutes.ts
│   │   └── telefoneRoutes.ts
│   └── index.ts
├── index.html
├── prisma.config.ts
├── .env
├── package.json
└── tsconfig.json
```

---

## Tecnologias utilizadas

- **Node.js** — Ambiente de execução JavaScript
- **Express** — Framework web para a API
- **TypeScript** — Tipagem estática
- **Prisma ORM** — Mapeamento objeto-relacional
- **PostgreSQL** — Banco de dados relacional
- **CORS** — Habilita requisições do frontend para a API

---

## Possíveis erros

**Erro de conexão com o banco:**
Verifique se o PostgreSQL está rodando e se a senha no `.env` está correta.

**Porta 3000 em uso:**
Altere a porta no arquivo `src/index.ts` na linha `app.listen(3000, ...)`.

**`npx prisma generate` com erro:**
Certifique-se de que o arquivo `prisma.config.ts` está na raiz do projeto e que o `.env` contém a `DATABASE_URL`.
