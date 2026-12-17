# Testes

```powershell
uv run task test
```

Esse comando roda o lint, os 142 testes e gera a cobertura em `htmlcov/`. O Docker precisa estar aberto.

## Tipos de teste

| Tipo | Testa |
| --- | --- |
| Unitário | Uma parte isolada |
| Integração | Partes juntas, como API e banco |
| Ponta a ponta | O sistema completo, como o usuário usa |

A maior parte aqui é de **integração**: a requisição passa por todas as camadas até um PostgreSQL de verdade.

## AAA: Arrange, Act, Assert

```python
def test_cadastro(client, dados_usuario):          # Arrange: fixtures
    response = client.post('/usuarios/', json=dados_usuario)   # Act

    assert response.status_code == HTTPStatus.CREATED          # Assert
    assert set(response.json()) == {'id', 'email', 'data_criacao'}
```

Em cada rota, vale conferir: status, corpo, erros previstos, validação de entrada e efeito no sistema.

## Fixtures

Fixtures preparam o cenário e ficam no `conftest.py`, para serem reaproveitadas.

| Fixture | Entrega |
| --- | --- |
| `client` | Cliente ligado ao banco de teste |
| `usuario`, `token`, `cabecalho` | Conta autenticada |
| `outro_usuario`, `cabecalho_outro` | Segunda conta, para testar isolamento |
| `tarefas_criadas` | Tarefas prontas |

Um teste pode receber vários casos com `parametrize`:

```python
@pytest.mark.parametrize('query', ['pagina=0', 'pagina=-1', 'limite=0'])
def test_paginacao_invalida(client, query):
```

## Ferramentas

- **testcontainers:** cria um PostgreSQL temporário por execução; as tabelas são recriadas a cada teste.
- **dependency_overrides:** troca a sessão da aplicação pela de teste.
- **freezegun:** "congela" o relógio para testar vencimento sem esperar.
- **factory-boy:** gera usuários diferentes.
- **pytest-cov:** mede a cobertura (mínimo 80%; o projeto está em 98%).

Cobertura mostra o que **não** foi executado, mas não garante que o resto está certo: o que garante é o `assert`.

## Por que sair do SQLite

Os testes começaram em um banco em memória. Testar no mesmo banco da produção evita diferenças escondidas, como a precisão das datas.
