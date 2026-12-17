# Arquitetura em camadas

A arquitetura define como o código é organizado e como as partes conversam. A regra é simples: **cada camada só conhece a seguinte**.

```mermaid
flowchart LR
    R[Router<br/>view] --> C[Controller] --> S[Service<br/>caso de uso] --> M[Model] --> B[(Banco)]
    SC[Schemas] -.validam entrada e saída.- R
```

## MVC sem telas

No MVC clássico, a *view* é a página HTML. Em uma API REST não há página, então **as rotas fazem o papel da view** e os schemas definem o que o cliente envia e recebe.

| Camada | Pasta | Faz | Não faz |
| --- | --- | --- | --- |
| Router | `app/routers/` | Caminho, parâmetros, status, documentação | Regra de negócio |
| Controller | `app/controllers/` | Chama o service e traduz erros em HTTP | Consulta ao banco |
| Service | `app/services/` | Regras de negócio e consultas | Importar FastAPI |
| Model | `app/models/` | Tabelas e restrições | Validar requisição |

## Uma requisição de ponta a ponta

`GET /tarefas/{id}`:

**1. Router** recebe o pedido e suas dependências:

```python
async def listar_tarefa_por_id(
    session: SessionDep, usuario: CurrentUser, id: UUID
):
    return await tarefa_controller.buscar(session, usuario, id)
```

**2. Controller** chama o caso de uso e converte o erro de negócio em HTTP:

```python
async def buscar(session: AsyncSession, usuario: Usuario, id: UUID):
    try:
        return _publica(await tarefa_service.buscar(session, usuario, id))
    except TarefaNaoEncontrada:
        raise _nao_encontrada('A tarefa não foi encontrada...')
```

**3. Service** aplica a regra: cada um só enxerga as próprias tarefas.

```python
def _do_usuario(usuario: Usuario):
    return select(Tarefa).where(Tarefa.usuario_id == usuario.id)


async def buscar(session: AsyncSession, usuario: Usuario, id: UUID) -> Tarefa:
    tarefa = await session.scalar(_do_usuario(usuario).where(Tarefa.id == id))
    if tarefa is None:
        raise TarefaNaoEncontrada
    return tarefa
```

**4. Schema** de saída filtra o que volta ao cliente.

## Por que o service não conhece HTTP

Ele lança `TarefaNaoEncontrada`, não `404`. Assim a regra continua válida se um dia for usada por um script ou outra interface, e é o controller que decide como cada erro aparece na web.

## Injeção de dependências

`SessionDep` e `CurrentUser` são "pedidos" que a rota faz ao FastAPI:

- o framework cria a sessão do banco e a fecha ao final;
- lê o token, valida e entrega o usuário;
- nos testes, a sessão é trocada com `app.dependency_overrides`, sem mudar uma linha da aplicação.

## Benefícios

Menos acoplamento, manutenção mais fácil, testes mais simples e responsabilidades separadas. O custo é ter mais arquivos, e ele se paga quando algo precisa mudar: trocar a lista em memória por PostgreSQL mudou os services sem alterar o contrato da API.
