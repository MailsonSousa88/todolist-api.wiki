# Programação assíncrona

Uma API passa boa parte do tempo **esperando** o banco. Com código síncrono, essa espera ocupa quem está atendendo. Com `async`/`await`, o servidor atende outra requisição enquanto espera.

```mermaid
sequenceDiagram
    participant E as Event loop
    participant B as Banco
    E->>B: consulta da requisição 1 (await)
    E->>B: consulta da requisição 2 (await)
    B-->>E: resposta 1
    B-->>E: resposta 2
```

## Na prática

```python
async def excluir(session: AsyncSession, usuario: Usuario, id: UUID) -> None:
    await session.delete(await buscar(session, usuario, id))
    await session.commit()
```

- `async def` cria uma corrotina.
- `await` suspende a função até o resultado chegar.
- O **event loop** decide quem continua.

`async` não deixa uma consulta mais rápida; permite atender **mais requisições ao mesmo tempo**.

## O que não é espera

O Argon2 gasta **processador**. Rodado direto, travaria o loop, então vai para outra thread:

```python
await run_in_threadpool(verify_password, senha, senha_hash)
```

## Cuidados com o SQLAlchemy async

- `expire_on_commit=False`: ler um atributo expirado exigiria uma consulta escondida, sem `await`, e falharia.
- `await session.refresh(...)` busca os valores calculados pelo banco, como as datas.
- As tags são carregadas junto com a tarefa (`lazy='selectin'`).

## Windows

O `psycopg` assíncrono não funciona com o `ProactorEventLoop`, padrão do Windows. O `task run` já usa o loop certo. Sem recarga automática:

```powershell
uv run uvicorn app.main:app --loop asyncio:SelectorEventLoop
```
