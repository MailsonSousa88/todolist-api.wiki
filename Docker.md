# Docker

| Conceito | O que é |
| --- | --- |
| Imagem | Pacote com o programa e suas dependências |
| Contêiner | Imagem em execução |
| Volume | Dados que sobrevivem ao contêiner |
| Compose | Vários serviços descritos em um arquivo |

## Dockerfile

1. Parte de `python:3.12-slim`.
2. Copia primeiro os arquivos de dependências, para aproveitar o cache.
3. Instala com `uv sync --locked --no-dev`.
4. Copia o código e usa um usuário **sem root**.

O `.dockerignore` impede que `.env`, testes e caches entrem na imagem.

## Compose

```mermaid
flowchart LR
    U[Sua máquina<br/>8000] --> A[api]
    A -->|banco:5432| B[banco: postgres:18]
    B --> V[(volume)]
```

- O `healthcheck` usa `pg_isready`, e a API só sobe com o banco saudável (`condition: service_healthy`).
- Dentro da rede do Compose, o banco é alcançado pelo **nome do serviço**.
- As portas ficam presas em `127.0.0.1`.

## entrypoint.sh

```sh
set -e
alembic upgrade head
exec fastapi run app/main.py --host 0.0.0.0 --port 8000
```

Se a migração falhar, a API não sobe. O `.gitattributes` mantém a quebra de linha do Linux, mesmo editando no Windows.

## Comandos

| Comando | Efeito |
| --- | --- |
| `docker compose up -d --build` | Constrói e sobe |
| `docker compose logs -f api` | Acompanha a API |
| `docker compose down` | Para; os dados ficam |
| `docker compose down -v` | **Apaga o banco. Não use.** |
