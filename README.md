# Orçamento Pessoal 50-30-20

Sistema de orçamento pessoal baseado na regra 50-30-20, integrado com PostgreSQL e Prisma.

## 🚀 Funcionalidades

- **Gestão de Rendas Mensais**: Cadastro e controle de rendas por mês/ano
- **Categorização 50-30-20**: 
  - 50% para Necessidades
  - 30% para Desejos  
  - 20% para Reservas/Metas
- **Painel Anual**: Visualização consolidada do ano com gráficos
- **Import/Export**: Backup e restauração de dados
- **Interface Responsiva**: Design moderno com tema escuro

## 🛠️ Tecnologias

- **Frontend**: HTML5, CSS3 (Tailwind), JavaScript (ES6+)
- **Backend**: Node.js, Express.js
- **Banco de Dados**: PostgreSQL
- **ORM**: Prisma
- **Gráficos**: Chart.js

## 📋 Pré-requisitos

- Node.js (versão 16 ou superior)
- PostgreSQL (versão 12 ou superior)
- npm ou yarn

## 🔧 Instalação

1. **Clone o repositório** (se aplicável) ou navegue até a pasta do projeto:
```bash
cd financial
```

2. **Instale as dependências**:
```bash
npm install
```

3. **Configure o banco de dados**:
   - Crie um banco PostgreSQL chamado `orcamento_503020`
   - Copie o arquivo `config.env` para `.env` e configure a string de conexão:
   ```env
   DATABASE_URL="postgresql://username:password@localhost:5432/orcamento_503020?schema=public"
   PORT=3000
   NODE_ENV=development
   ```

4. **Configure o Prisma**:
```bash
# Gera o cliente Prisma
npm run db:generate

# Cria as tabelas no banco de dados
npm run db:push
```

5. **Inicie o servidor**:
```bash
# Modo desenvolvimento (com auto-reload)
npm run dev

# Modo produção
npm start
```

6. **Acesse a aplicação**:
   - Abra seu navegador em `http://localhost:3000`

## 📊 Estrutura do Banco de Dados

### Tabela `rendas_mensais`
- `id`: Identificador único
- `mesAno`: Mês/Ano no formato YYYY-MM (ex: 2025-01)
- `valor`: Valor da renda em euros
- `createdAt`: Data de criação
- `updatedAt`: Data de atualização

### Tabela `transacoes`
- `id`: Identificador único
- `data`: Data da transação
- `descricao`: Descrição da transação
- `categoria`: Categoria (Necessidade, Desejo, Reserva/Meta)
- `valor`: Valor da transação em euros
- `createdAt`: Data de criação
- `updatedAt`: Data de atualização

## 🔄 API Endpoints

### Rendas
- `GET /api/rendas` - Lista todas as rendas
- `POST /api/rendas` - Cria/atualiza renda

### Transações
- `GET /api/transacoes` - Lista todas as transações
- `POST /api/transacoes` - Cria nova transação
- `PUT /api/transacoes/:id` - Atualiza transação
- `DELETE /api/transacoes/:id` - Exclui transação

### Backup/Import
- `GET /api/backup` - Exporta todos os dados
- `POST /api/import` - Importa dados

## 📁 Estrutura do Projeto

```
financial/
├── lib/
│   └── prisma.js          # Cliente Prisma
├── prisma/
│   └── schema.prisma      # Schema do banco
├── orcamento.html         # Interface principal
├── script.js             # JavaScript do frontend
├── server.js             # Servidor Express
├── package.json          # Dependências
├── config.env            # Configurações (renomear para .env)
└── README.md             # Este arquivo
```

## 🚀 Scripts Disponíveis

- `npm run dev` - Inicia em modo desenvolvimento
- `npm start` - Inicia em modo produção
- `npm run db:generate` - Gera cliente Prisma
- `npm run db:push` - Sincroniza schema com banco
- `npm run db:migrate` - Executa migrações
- `npm run db:studio` - Abre Prisma Studio

## 🔧 Configuração do PostgreSQL

1. **Instale o PostgreSQL** no seu sistema
2. **Crie o banco de dados**:
```sql
CREATE DATABASE orcamento_503020;
```
3. **Configure a string de conexão** no arquivo `.env`:
```env
DATABASE_URL="postgresql://seu_usuario:sua_senha@localhost:5432/orcamento_503020?schema=public"
```

## 📱 Como Usar

1. **Defina sua renda mensal** no campo "Sua Renda Líquida Mensal"
2. **Adicione transações** usando o formulário à esquerda
3. **Categorize cada transação** como:
   - Necessidade (50%)
   - Desejo (30%)
   - Reserva/Meta (20%)
4. **Acompanhe o progresso** nos cards de resumo
5. **Visualize o painel anual** clicando em "Painel Anual & Gráficos"
6. **Faça backup** usando os botões de Importar/Exportar

## 🐛 Solução de Problemas

### Erro de conexão com banco
- Verifique se o PostgreSQL está rodando
- Confirme a string de conexão no `.env`
- Teste a conexão: `psql -h localhost -U seu_usuario -d orcamento_503020`

### Erro de dependências
- Execute `npm install` novamente
- Verifique a versão do Node.js: `node --version`

### Erro de permissões
- Verifique se o usuário PostgreSQL tem permissões no banco
- Execute: `GRANT ALL PRIVILEGES ON DATABASE orcamento_503020 TO seu_usuario;`

## 📄 Licença

MIT License - veja o arquivo LICENSE para detalhes.

## 👨‍💻 Autor

Emile Tavares - Desenvolvedor Full Stack
