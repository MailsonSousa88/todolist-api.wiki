# Wiki da API de Lista de Tarefas

Esta wiki explica a API de ponta a ponta: o que ela faz, como cada parte funciona e quais conceitos de **Programação para Internet II** aparecem em cada uma.

## O que a API faz

Cada pessoa se cadastra, faz login e gerencia as próprias tarefas. Os dados ficam em PostgreSQL e as rotas respondem em JSON.

```mermaid
flowchart LR
    C[Cliente] -->|HTTP + JSON| A[API FastAPI]
    A -->|SQLAlchemy| B[(PostgreSQL)]
```

## Trilha de leitura

| # | Página | Conceitos |
| --- | --- | --- |
| 1 | [Fundamentos da Web](Fundamentos-da-Web) | Cliente-servidor, HTTP, métodos, status, REST |
| 2 | [Do zero à primeira requisição](Primeiros-Passos) | Execução e uso completo da API |
| 3 | [Arquitetura em camadas](Arquitetura) | MVC, router, controller, service, injeção de dependências |
| 4 | [Validação com schemas](Validacao-com-Schemas) | Pydantic, entrada, saída, query parameters |
| 5 | [Banco de dados](Banco-de-Dados) | ORM, models, sessão, migrações |
| 6 | [Autenticação e segurança](Autenticacao-e-Seguranca) | Hash, JWT, autorização |
| 7 | [Programação assíncrona](Programacao-Assincrona) | async, await, event loop |
| 8 | [Testes](Testes) | Pytest, fixtures, testcontainers, cobertura |
| 9 | [Docker](Docker) | Imagem, Compose, volumes |
| 10 | [Lições aprendidas](Licoes-Aprendidas) | Problemas reais e como foram resolvidos |

## Informações da atividade

- **Disciplina:** Programação para Internet II
- **Professor:** Jonathas Jivago
- **Aluno:** F. Mailson da Silva Sousa
- **Código:** [repositório](https://github.com/MailsonSousa88/todolist-api)
