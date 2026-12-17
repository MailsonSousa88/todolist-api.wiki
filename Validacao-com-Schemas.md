# Validação com schemas

Nada que vem do cliente é confiável. Os schemas do **Pydantic** (`app/schemas/`) conferem os dados antes de qualquer regra rodar e filtram o que sai.

## Entrada

```python
class TarefaSchema(BaseModel):
    titulo: Annotated[
        str,
        Field(min_length=10, max_length=80, pattern=SEM_CARACTERE_NULO),
    ]
    descricao: Annotated[
        str | None, Field(max_length=2000, pattern=SEM_CARACTERE_NULO)
    ] = None
    tags: Annotated[list[Tag], Field(max_length=20)] = []
```

Se algo não atender, o FastAPI responde `422` sem executar a rota.

Limites de tamanho também são segurança: sem eles, um texto ou uma senha enormes ocupariam o servidor.

## Saída

```python
class UsuarioPublico(BaseModel):
    model_config = ConfigDict(from_attributes=True)

    id: UUID
    email: str
    data_criacao: datetime
```

O model `Usuario` tem `senha_hash`, mas o schema de resposta não. Por isso o hash nunca sai da API.

| Schema | Uso |
| --- | --- |
| `TarefaSchema` | Criar |
| `TarefaSchemaAtualizado` | Atualizar (`concluida` obrigatório) |
| `TarefaSchemaPublico` | Responder |
| `TarefaSchemaPaginada` | Responder listagem paginada |
| `FiltroTarefa` | Query parameters da listagem |
| `UsuarioSchema` / `UsuarioPublico` | Entrada e saída de usuários |
| `Token` | Resposta do login |

## Query parameters como schema

Em vez de nove parâmetros soltos na rota:

```python
class FiltroTarefa(BaseModel):
    model_config = ConfigDict(extra='forbid')
    ...
    ordenar_por: Literal['id', 'titulo', 'data_criacao', 'data_atualizacao']
    limite: int | None = Field(None, ge=1, le=100)
```

```python
async def listar_tarefas(..., filtro: Annotated[FiltroTarefa, Query()]):
```

- `extra='forbid'`: um parâmetro digitado errado gera `422`, em vez de ser ignorado.
- `Literal`: só se ordena por campos permitidos.
- `ge` e `le`: limitam os números.

## Erro que não vaza

A resposta padrão de `422` repete o que foi enviado, o que devolveria a senha. Um tratador em `app/config/erros.py` deixa só `type`, `loc` e `msg`:

```json
{ "detail": [ { "type": "string_too_short", "loc": ["body", "titulo"], "msg": "…" } ] }
```
