# Teste Técnico — Fullstack Sênior

## Contexto

Este teste simula o desenvolvimento de uma feature real do nosso backoffice interno — um CRM construído com a stack que você vai usar no dia a dia aqui. O objetivo é avaliar como você organiza, implementa e entrega um sistema fullstack completo usando as tecnologias do nosso ambiente de produção.

---

## O que você vai construir

**Mini URL Shortener com Analytics**

Um sistema completo de encurtamento de URLs com rastreamento de cliques e dashboard de métricas.

### Funcionalidades obrigatórias

**Autenticação**
- `POST /auth/login` — login com email e senha, retorna JWT
- Todas as rotas (exceto o redirect público) devem exigir token JWT válido

**Links Curtos (CRUD)**
- `POST /links` — cria um link curto a partir de uma URL longa (gera slug automaticamente)
- `GET /links` — lista todos os links com contagem de cliques
- `DELETE /links/:id` — remove um link

**Redirect público**
- `GET /r/:slug` — redireciona para a URL original e **enfileira o clique via BullMQ** (não salva diretamente no banco)

**Worker de cliques**
- Um worker BullMQ consome a fila de cliques e persiste cada evento no MongoDB
- O click deve ser salvo com: `linkId`, `timestamp`, e qualquer metadata relevante (ex: IP, user-agent)

**Métricas**
- `GET /links/:id/metrics` — retorna total de cliques e cliques agrupados por dia

**Frontend**
- Tela de login
- Dashboard com lista de links, criação de novo link e botão de deletar
- Tela de métricas de um link (gráfico ou tabela com cliques por dia)

---

## Stack obrigatória

Você **deve** usar exatamente estas tecnologias. Não substitua nenhuma delas.

### Backend
| Tecnologia | Uso esperado |
|---|---|
| **Bun** | Runtime (não use Node.js) |
| **Elysia v1** | Framework HTTP |
| **TypeScript** | Linguagem — tipagem obrigatória |
| **MongoDB + Mongoose v9** | Banco de dados principal |
| **BullMQ + Redis** | Fila assíncrona para processamento de cliques |
| **JWT (jsonwebtoken)** | Autenticação |
| **bcryptjs** | Hash de senha |

### Frontend
| Tecnologia | Uso esperado |
|---|---|
| **React 19** | Framework de UI |
| **Vite** | Build tool |
| **TypeScript** | Linguagem — tipagem obrigatória |
| **shadcn/ui + Radix UI** | Componentes de interface |
| **Tailwind CSS v4** | Estilização |
| **React Router DOM v7** | Roteamento entre páginas |
| **Lucide React** | Ícones |

---

## Estrutura esperada

```
/
├── backend/          # Bun + Elysia
│   ├── src/
│   │   ├── routes/
│   │   ├── models/
│   │   ├── workers/
│   │   └── index.ts
│   └── package.json
│
└── frontend/         # React 19 + Vite
    ├── src/
    │   ├── pages/
    │   ├── components/
    │   └── main.tsx
    └── package.json
```

---

## Como rodar

Inclua no seu README instruções claras para:

1. Subir MongoDB e Redis (pode usar Docker)
2. Instalar dependências e configurar variáveis de ambiente
3. Rodar o backend e o frontend
4. Criar um usuário inicial para testar o login

---

## Critérios de avaliação

| Critério | O que observamos |
|---|---|
| **Uso correto da stack** | Todas as tecnologias listadas sendo usadas de forma adequada |
| **BullMQ de verdade** | Cliques passam pela fila — não são salvos direto no banco no momento do redirect |
| **Tipagem TypeScript** | Sem `any` desnecessário, tipos bem definidos para models e endpoints |
| **Organização do código** | Separação clara de responsabilidades (routes, models, workers) |
| **Frontend funcional** | shadcn/ui sendo usado, interface usável, React Router configurado |
| **README claro** | Conseguimos rodar o projeto seguindo suas instruções |

---

## Entrega

- Suba o código em um repositório público no GitHub
- Abra uma Pull Request ou nos envie o link do repositório
- Inclua um README com instruções de execução

Qualquer dúvida, entre em contato.
