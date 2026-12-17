# Banco de dados

## ORM e driver

O **ORM** (SQLAlchemy) liga o mundo dos objetos ao das tabelas. O **driver** (psycopg) faz a conexão com o PostgreSQL.

```mermaid
flowchart LR
    O[Objetos Python] --> ORM[SQLAlchemy] --> D[psycopg] --> P[(PostgreSQL)]
```

| Python | Banco |
| --- | --- |
| Classe (model) | Tabela |
| Objeto | Linha |
| Atributo | Coluna |
| `select(...).where(...)` | `SELECT ... WHERE ...` |

## Tabelas

```mermaid
erDiagram
    usuarios ||--o{ tarefas : possui
    tarefas ||--o{ tarefa_tags : tem
    usuarios {
        uuid id PK
        string email UK
        string senha_hash
        int token_version
        datetime data_criacao
    }
    tarefas {
        uuid id PK
        uuid usuario_id FK
        string titulo
        text descricao
        bool concluida
        datetime data_criacao
        datetime data_atualizacao
    }
    tarefa_tags {
        uuid tarefa_id PK
        int posicao PK
        string tag
    }
```

- **Chave primária** identifica a linha; **chave estrangeira** liga tabelas.
- `ondelete='CASCADE'`: excluir o usuário exclui as tarefas e as tags.
- **Restrições no banco** (e-mail único, título mínimo) valem mesmo para quem não passa pela API.
- `naming_convention` dá nomes previsíveis às restrições, para as migrações poderem alterá-las.

## Por que as tags têm tabela própria

Havia três opções: `ARRAY`, `JSON` ou tabela. A tabela permite filtrar pela tag exata com SQL comum e guardar a ordem de envio.

## Sessão

Cada requisição abre uma sessão, usa e fecha. Os valores das consultas ficam fora dos logs:

```python
create_async_engine(url, echo=False, hide_parameters=True, pool_pre_ping=True)
```

## Consultas

Filtros, ordenação e paginação são feitos **no banco**, não em listas Python.

```python
consulta = consulta.where(Tarefa.titulo.icontains(filtro.titulo, autoescape=True))
```

- O ORM envia os valores como parâmetros, o que evita **SQL injection**.
- `autoescape` faz `%` e `_` serem procurados como texto.
- A ordenação desempata por `id`, para a paginação não repetir itens.
- `total` vem de um `count` separado; a página, de `offset` e `limit`.

## Migrações com Alembic

Migrações são o histórico versionado do esquema.

```powershell
uv run alembic revision --autogenerate -m "descricao"
uv run alembic upgrade head
```

Sempre revise o arquivo gerado. Neste projeto, a sequência foi: tabela de tarefas → usuários → versão do token → dono da tarefa. Na última, `usuario_id` aceita nulo para não apagar tarefas antigas.
