# Atividade-01---Prisma-
Atividade feita em sala no dia 06/03 sobre manipulação de rotas e configs de primas
Pré-requisitos
Antes de começar, certifique-se de ter instalado:

Node.js v18 ou superior
PostgreSQL v14 ou superior
pgAdmin 4 (opcional, para visualizar o banco)
VS Code (recomendado)


Instalação
1. Clone ou baixe o projeto
bashgit clone <url-do-repositorio>
cd Atividade01
Ou extraia o arquivo .zip na sua máquina e abra a pasta no terminal.
2. Instale as dependências
bashnpm install
3. Configure o banco de dados
Crie um banco de dados no PostgreSQL. Pelo pgAdmin:

Abra o pgAdmin 4
Clique com o botão direito em Databases → Create → Database
Dê o nome Carros e clique em Save

4. Configure o arquivo .env
Na raiz do projeto, crie um arquivo chamado .env com o seguinte conteúdo:
envDATABASE_URL="postgresql://postgres:SUA_SENHA@localhost:5432/Carros"

Substitua SUA_SENHA pela senha do seu PostgreSQL (padrão: postgres ou 123).

5. Configure o prisma.config.ts
Na raiz do projeto, crie o arquivo prisma.config.ts:
typescriptimport 'dotenv/config'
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
6. Gere as migrações e sincronize o banco
bashnpx prisma migrate dev --name init
npx prisma generate

Esses comandos criam as tabelas pessoa, carro, pessoa_por_carro e telefone no banco de dados.


Executando o projeto
Backend (API)
bashnpm run dev
A API estará disponível em: http://localhost:3000
Frontend
Abra o arquivo index.html diretamente no navegador com duplo clique.

Importante: o backend precisa estar rodando antes de abrir o frontend.


Rotas da API
Veículos
MétodoRotaDescriçãoGET/carrosLista todos os veículosGET/carros/:idBusca veículo por IDPOST/carrosCria um novo veículoPUT/carros/:idAtualiza um veículoDELETE/carros/:idRemove um veículo
Clientes
MétodoRotaDescriçãoGET/pessoasLista todos os clientesGET/pessoas/:idBusca cliente por IDPOST/pessoasCria um novo clientePUT/pessoas/:idAtualiza um clienteDELETE/pessoas/:idRemove um cliente
Telefones
MétodoRotaDescriçãoGET/telefonesLista todos os telefonesGET/telefones/pessoa/:pessoaIdLista telefones de um clientePOST/telefonesCadastra um telefonePUT/telefones/:idAtualiza um telefoneDELETE/telefones/:idRemove um telefone
Associações
MétodoRotaDescriçãoGET/associacoesLista todas as associaçõesPOST/associacoesAssocia um cliente a um veículoDELETE/associacoes/:idRemove uma associação

Estrutura do projeto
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

Tecnologias utilizadas

Node.js — Ambiente de execução JavaScript
Express — Framework web para a API
TypeScript — Tipagem estática
Prisma ORM — Mapeamento objeto-relacional
PostgreSQL — Banco de dados relacional
CORS — Habilita requisições do frontend para a API


Possíveis erros
Erro de conexão com o banco:
Verifique se o PostgreSQL está rodando e se a senha no .env está correta.
Porta 3000 em uso:
Altere a porta no arquivo src/index.ts na linha app.listen(3000, ...).
npx prisma generate com erro:
Certifique-se de que o arquivo prisma.config.ts está na raiz do projeto e que o .env contém a DATABASE_URL.
