# QuitaAí 💸

Sistema web **mobile-first** para controle de vendas a prazo: cadastro de clientes e produtos, vendas parceladas, registro de pagamentos e acompanhamento do que está em aberto, vencendo ou vencido.

![Go](https://img.shields.io/badge/Go-00ADD8?style=for-the-badge&logo=go&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

---

## 📌 Sobre o projeto

Quem vende fiado ou parcelado costuma controlar tudo em caderno ou planilha: quem comprou, quanto falta pagar e quando vence cada parcela. O **QuitaAí** nasceu para resolver isso de forma simples, pensado para uso direto no celular.

Com ele é possível:

- saber de relance quais vendas estão **em aberto, vencendo em breve, vencidas ou quitadas**;
- dividir uma venda em **parcelas** com vencimentos mensais;
- registrar pagamentos (**PIX** ou **espécie**) e ver o saldo se atualizar automaticamente;
- manter o **estoque** e o histórico de clientes organizados.

## 📱 Telas

<p align="center">
  <img src="docs/inicio.png" width="23%" alt="Tela inicial" />
  <img src="docs/vendas.png" width="23%" alt="Lista de vendas" />
  <img src="docs/detalhes-venda.png" width="23%" alt="Detalhes da venda" />
  <img src="docs/produtos.png" width="23%" alt="Lista de produtos" />
</p>

<p align="center"><sub>Início · Vendas · Detalhes da venda · Produtos</sub></p>

## ✨ Funcionalidades

**Clientes**
- Cadastro, edição e exclusão (nome, telefone e observações)
- Proteção do histórico: um cliente com vendas cadastradas não pode ser excluído

**Produtos**
- Cadastro com nome, código único, categoria, preço de custo, preço de venda e estoque
- Edição e exclusão

**Vendas**
- Criação de venda com cliente, data da compra, primeiro vencimento e número de parcelas
- Adição de vários produtos à venda, com validação de estoque
- Listagem separada em abas **Abertas** e **Quitadas**
- Tela de detalhes com itens, parcelas e histórico de pagamentos
- Status automático: `EM ABERTO`, `VENCE EM BREVE`, `VENCIDO` e `QUITADO`

**Pagamentos**
- Registro por PIX ou espécie, com data informada ou data atual
- Valor distribuído automaticamente entre as parcelas abertas, da mais antiga para a mais nova
- Atualização do saldo e do status da venda a cada pagamento

**Painel inicial**
- Resumo das vendas recentes e acesso rápido para criar uma nova venda

## 🧠 Regras de negócio

| Regra | Como funciona |
|---|---|
| **Valores em centavos** | Os cálculos de pagamento e parcelas são feitos em centavos (inteiros), evitando erros de precisão do `float64` |
| **Vencimento mensal** | As parcelas mantêm o mesmo dia a cada mês. Se o mês não tiver o dia (ex.: 31), usa o último dia disponível (31/01 → 28/02) |
| **Pagamento transacional** | O pagamento roda dentro de uma transação, com `FOR UPDATE` nas parcelas, garantindo que parcelas, venda e histórico sejam atualizados juntos |
| **Ordem de abatimento** | O valor pago é distribuído pelas parcelas abertas ordenadas por vencimento e número da parcela |
| **Status da venda** | `QUITADO` quando o saldo é zero; `VENCIDO` quando o vencimento já passou; `VENCE_EM_BREVE` quando faltam 7 dias ou menos; `EM_ABERTO` nos demais casos |
| **Estoque** | Não é possível adicionar à venda uma quantidade maior do que a disponível |
| **Integridade no banco** | `CHECK` constraints impedem valores negativos, parcelas inválidas e pagamento maior que o valor da parcela |

## 🛠️ Tecnologias

**Backend**
- [Go](https://go.dev/) com `net/http` da biblioteca padrão
- [PostgreSQL 16](https://www.postgresql.org/) com o driver [`lib/pq`](https://github.com/lib/pq)
- Docker Compose para o banco de dados

**Frontend**
- [React 19](https://react.dev/)
- [Vite](https://vite.dev/)
- [Oxlint](https://oxc.rs/docs/guide/usage/linter) para linting
- CSS puro, com layout mobile-first

## 📂 Estrutura do projeto

```
quitai/
├── backend/
│   ├── database/
│   │   ├── database.go          # conexão com o PostgreSQL
│   │   └── migrations/          # scripts SQL das tabelas
│   ├── handlers/                # regras e endpoints (clientes, produtos, vendas, itens, pagamentos)
│   ├── models/                  # structs de domínio
│   ├── main.go                  # rotas, CORS e inicialização do servidor
│   └── go.mod
├── frontend/
│   ├── src/
│   │   ├── App.jsx              # telas e lógica da interface
│   │   └── App.css
│   └── package.json
├── docker-compose.yml           # PostgreSQL
└── migracao_parcelas.sql        # criação da tabela de parcelas
```

## 🗄️ Modelo de dados

```
clientes ──< vendas ──< venda_itens >── produtos
                │
                └──< parcelas
```

- **clientes**: nome, telefone, observações
- **produtos**: nome, código (único), categoria, preço de custo, preço de venda, estoque
- **vendas**: cliente, data da compra, vencimento, total, valor pago, saldo, status e total de parcelas
- **venda_itens**: produto, quantidade, preço unitário e subtotal
- **parcelas**: número, valor, vencimento, valor pago e status

## 🔌 API

Base URL: `http://localhost:8082`

| Método | Rota | Descrição |
|---|---|---|
| `POST` | `/clientes` | Cadastra um cliente |
| `GET` | `/clientes/listar` | Lista os clientes |
| `PUT` | `/clientes/{id}` | Edita um cliente |
| `DELETE` | `/clientes/{id}` | Exclui um cliente (bloqueado se houver vendas) |
| `POST` | `/produtos` | Cadastra um produto |
| `GET` | `/produtos/listar` | Lista os produtos |
| `PUT` | `/produtos/{id}` | Edita um produto |
| `DELETE` | `/produtos/{id}` | Exclui um produto |
| `POST` | `/vendas` | Cria uma venda |
| `GET` | `/vendas/listar` | Lista as vendas |
| `GET` | `/vendas/{id}` | Detalha uma venda (itens e parcelas) |
| `POST` | `/vendas/itens` | Adiciona um item a uma venda |
| `POST` | `/pagamentos` | Registra um pagamento |
| `GET` | `/pagamentos?venda_id={id}` | Lista os pagamentos de uma venda |

**Exemplo: registrar um pagamento**

```bash
curl -X POST http://localhost:8082/pagamentos \
  -H "Content-Type: application/json" \
  -d '{
    "venda_id": 1,
    "parcela_id": 1,
    "valor": 50.00,
    "forma_pagamento": "PIX",
    "data_pagamento": "2026-10-15"
  }'
```

## 🚀 Como executar

### Pré-requisitos

- [Go](https://go.dev/dl/) (versão indicada no `go.mod`)
- [Node.js](https://nodejs.org/) 20+
- [Docker](https://www.docker.com/) e Docker Compose

### 1. Clone o repositório

```bash
git clone https://github.com/MarcosJose/quitai.git
cd quitai
```

### 2. Suba o banco de dados

```bash
docker compose up -d
```

O PostgreSQL ficará disponível na porta `5434`.

> ⚠️ Antes de subir, defina a senha do banco em `docker-compose.yml` e use o mesmo valor em `backend/database/database.go`.

### 3. Crie as tabelas

Execute os scripts na ordem abaixo (clientes precisa vir antes de vendas):

```bash
docker exec -i quitai-postgres psql -U quitai -d quitai < backend/database/migrations/001_create_produtos.sql
docker exec -i quitai-postgres psql -U quitai -d quitai < backend/database/migrations/002_create_clientes.sql
docker exec -i quitai-postgres psql -U quitai -d quitai < backend/database/migrations/002_create_vendas.sql
docker exec -i quitai-postgres psql -U quitai -d quitai -c "ALTER TABLE vendas ADD COLUMN IF NOT EXISTS total_parcelas INTEGER NOT NULL DEFAULT 1;"
docker exec -i quitai-postgres psql -U quitai -d quitai < migracao_parcelas.sql
```

### 4. Inicie o backend

```bash
cd backend
go run .
```

A API ficará em `http://localhost:8082`.

### 5. Inicie o frontend

```bash
cd frontend
npm install
npm run dev -- --port 5174
```

Acesse `http://localhost:5174`. A porta 5174 é a liberada no CORS do backend.

## 🗺️ Próximos passos

- [ ] Autenticação de usuários
- [ ] Variáveis de ambiente para configuração do banco e da API
- [ ] Dividir o `App.jsx` em componentes menores
- [ ] Relatórios e filtros por período
- [ ] Lembretes de cobrança (ex.: mensagem por WhatsApp)
- [ ] Testes automatizados
- [ ] Deploy com Docker Compose completo (API + frontend + banco)

## 👨‍💻 Autor

**Marcos José**

[![GitHub](https://img.shields.io/badge/https://github.com/MarcosJose-SN-181717?style=flat&logo=github)](https://github.com/MarcosJose-SN)

---

Feito com ☕ e Go.
