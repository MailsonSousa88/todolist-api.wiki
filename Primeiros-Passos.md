# Do zero à primeira requisição

## 1. Subir a aplicação

É preciso ter Git, [uv](https://docs.astral.sh/uv/) e Docker.

```powershell
git clone https://github.com/MailsonSousa88/todolist-api.git
cd todolist-api
Copy-Item .env.example .env
uv sync
uv run python -c "import secrets; print(secrets.token_urlsafe(48))"
```

No `.env`, coloque o texto gerado em `SECRET_KEY` e troque a senha nas duas linhas em que ela aparece. Depois:

```powershell
docker compose up -d --build
```

Abra <http://127.0.0.1:8000/docs>.

## 2. Cadastrar

`POST /usuarios/`

```json
{ "email": "ana@exemplo.com", "senha": "uma-senha-forte" }
```

Resposta `201`, sem senha nem hash:

```json
{ "id": "…", "email": "ana@exemplo.com", "data_criacao": "…" }
```

## 3. Entrar

No Swagger, clique em **Authorize** e informe o e-mail (campo `username`) e a senha. Por baixo, isso chama `POST /auth/token` com um formulário e guarda o token para as próximas requisições.

## 4. Usar as tarefas

| Passo | Requisição | Resposta |
| --- | --- | --- |
| Criar | `POST /tarefas/` | `201` com `id`, datas e `concluida: false` |
| Listar | `GET /tarefas/` | `200` com as suas tarefas |
| Filtrar | `GET /tarefas/?tag=estudo&pagina=1` | `200` com `pagina`, `limite`, `total` e `tarefas` |
| Concluir | `PUT /tarefas/{id}` com `"concluida": true` | `200` |
| Excluir | `DELETE /tarefas/{id}` | `204` |

Corpo para criar:

```json
{
  "titulo": "Revisar a arquitetura em camadas",
  "descricao": "Reler a wiki antes da prova",
  "tags": ["estudo", "fastapi"]
}
```

## 5. Parar

```powershell
docker compose down
```

Os dados continuam no volume. **Nunca use `-v`**: isso apaga o banco.
