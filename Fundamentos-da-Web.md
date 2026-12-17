# Fundamentos da Web

## Cliente e servidor

O **cliente** faz um pedido (*request*) e o **servidor** responde (*response*). São papéis em uma conversa, não tipos de máquina: a nossa API é servidora para o navegador e cliente do PostgreSQL.

```mermaid
sequenceDiagram
    participant C as Cliente
    participant S as API
    participant B as Banco
    C->>S: GET /tarefas/
    S->>B: consulta
    B-->>S: linhas
    S-->>C: 200 + JSON
```

O backend concentra o processamento, as regras de negócio, a validação, a autenticação e o acesso aos dados. Este projeto não tem frontend: quem o representa é o Swagger em `/docs`.

## HTTP

Uma requisição tem método, URL, cabeçalhos e, às vezes, corpo:

```http
POST /tarefas/ HTTP/1.1
Host: localhost:8000
Authorization: Bearer <token>
Content-Type: application/json

{"titulo": "Estudar os fundamentos do HTTP", "tags": ["estudo"]}
```

A resposta tem código de status, cabeçalhos e corpo.

## Métodos e CRUD

| CRUD | Método | Exemplo na API | Idempotente? |
| --- | --- | --- | --- |
| Create | `POST` | `POST /tarefas/` | Não: repetir cria outra |
| Read | `GET` | `GET /tarefas/{id}` | Sim |
| Update | `PUT` | `PUT /tarefas/{id}` | Sim |
| Delete | `DELETE` | `DELETE /tarefas/{id}` | Sim: o estado final é o mesmo |

`PUT` **substitui** o recurso inteiro. `PATCH`, que esta API não usa, altera só parte dele.

## Códigos de status

| Faixa | Significado |
| --- | --- |
| `2xx` | Deu certo |
| `3xx` | Redirecionamento |
| `4xx` | Problema na requisição do cliente |
| `5xx` | Problema no servidor |

| Status | Quando aparece aqui |
| --- | --- |
| `200` | Consulta ou atualização |
| `201` | Recurso criado |
| `204` | Excluído, sem corpo |
| `307` | `/tarefas` redireciona para `/tarefas/` |
| `400` | Período invertido |
| `401` | Não sei quem você é |
| `403` | Sei quem você é, mas não pode |
| `404` | Não encontrado |
| `409` | E-mail já cadastrado |
| `422` | Dados não passaram na validação |

## REST

- A URL nomeia o **recurso** (`/tarefas`, `/usuarios`), e o método diz a ação.
- O servidor não guarda sessão: cada requisição leva o token. Isso é ser **stateless**.
- **Parâmetro de caminho** identifica um item: `/tarefas/{id}`.
- **Query parameter** filtra uma coleção: `/tarefas/?concluida=false`.
