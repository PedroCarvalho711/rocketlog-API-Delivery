#  Rocketlog API Delivery

API REST completa para gerenciamento de entregas e usuários, com foco em boas práticas, testes automatizados e integração com banco de dados.

---

 Visão Geral

Rocketlog é uma API construída com **Node.js (v18)** e **TypeScript**, usando **Express** para rotas, **Prisma 5.19.1** como ORM, e **PostgreSQL** como banco de dados. O projeto foi criado com foco em boas práticas, estrutura modular, validação de dados e testes automatizados com **Jest + Supertest**.

---

Funcionalidades

✔ Cadastro de usuários  
✔ Autenticação de sessões  
✔ Entregas associadas a usuários  
✔ Logs de entrega  
✔ Validação de entrada com Zod  
✔ Hash de senhas com bcrypt  
✔ Testes unitários e de integração  
✔ Estrutura organizada por domínio  
✔ Docker + PostgreSQL para desenvolvimento

---

Tecnologias Utilizadas

| Tecnologia | Propósito |
|------------|------------|
| **Node.js v18.18.0** | Ambiente de execução |
| **TypeScript** | Tipagem estática |
| **Express** | Framework HTTP |
| **Prisma 5.19.1** | ORM para banco de dados |
| **PostgreSQL** | Banco de dados relacional |
| **Docker & Docker Compose** | Containers de desenvolvimento |
| **Jest + Supertest** | Testes automatizados |
| **Zod** | Validação de dados |
| **bcrypt** | Hash de senhas |
| **NVM** | Gerenciamento de versões do Node |

---

## 📁 Estrutura do Projeto

rocketlog/
├─ prisma/
│ ├─ migrations/
│ └─ schema.prisma
├─ src/
│ ├─ configs/
│ ├─ controllers/
│ ├─ database/
│ │ └─ prisma.ts
│ ├─ middlewares/
│ ├─ routes/
│ ├─ tests/
│ ├─ types/
│ ├─ utils/
│ ├─ app.ts
│ └─ server.ts
├─ .env
├─ docker-compose.yml
├─ jest.config.ts
├─ package.json
└─ tsconfig.json

---

Antes de tudo, instale:

- **Docker Desktop**  
- **WSL2** (se estiver no Windows)  
- **NVM** para gerenciar Node.js

---

### 🛠️ Passo a passo

1. **Clone o repositório**

git clone https://github.com/PedroCarvalho711/rocketlog-API-Delivery.git
cd rocketlog-API-Delivery

npm install

nvm install 18.18.0
nvm use 18.18.0

Configure variáveis de ambiente

Crie um arquivo .env na raiz com:
DATABASE_URL="postgresql://postgres:postgres@localhost:5432/rocketlog?schema=public"

Setup com Docker
docker compose up -d
docker ps
docker compose down 

Prisma ORM

Seu schema Prisma define os modelos:
User — usuários da plataforma
Delivery — entregas relacionadas a usuários
DeliveryLog — logs de mudanças nas entregas

Exemplo de schema

model User {
  id       String @id @default(uuid())
  name     String
  email    String
  password String
  role     UserRole @default(customer)
  deliveries Delivery[]
  createdAT DateTime @default(now()) @map("created_at")
  updatedAT DateTime? @updatedAt @map("updated_at")
  @@map("users")
}

Comandos Prisma
npx prisma generate

Executando a API
npm run dev

Servidor iniciará em:

http://localhost:3333

Testes Automatizados

Execute os testes em modo desenvolvimento (watch):

npm run test:dev


Ou rode todos os testes uma única vez:

npm test

Endpoints Principais
Método	Rota	Descrição
POST	/users	Cria um novo usuário
POST	/sessions	Autentica um usuário
GET	/deliveries	Lista entregas
POST	/deliveries	Cria uma nova entrega
POST	/delivery-logs	Cria um log de entrega

(Adapte ou adicione endpoints se necessário)

🧠 Considerações Técnicas

Senha de usuário é armazenada com hash usando bcrypt.

Validação de campos é feita com Zod para segurança dos dados.

Teste isolado com Prisma e Jest garante confiabilidade.

📫 Contribuição

Contribuições e sugestões são bem-vindas!
Sinta-se à vontade para abrir uma issue ou enviar um pull request.

📝 Autor

Pedro Carvalho
🧑‍💻 GitHub: https://github.com/PedroCarvalho711






