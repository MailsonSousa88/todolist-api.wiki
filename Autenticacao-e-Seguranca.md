# Autenticação e segurança

- **Autenticação:** quem é você? (falhou: `401`)
- **Autorização:** você pode fazer isso? (falhou: `403`, ou `404` para não revelar que o item existe)

## Senhas: hash, nunca texto

A senha é transformada com **Argon2id**, uma função de mão única, com *salt* e propositalmente lenta. No login, a senha enviada é conferida contra o hash; ninguém consegue "descriptografar" o que está no banco.

## JWT

```mermaid
sequenceDiagram
    participant C as Cliente
    participant A as API
    C->>A: POST /auth/token (e-mail e senha)
    A-->>C: access_token
    C->>A: GET /tarefas/ + Authorization: Bearer
    A->>A: confere assinatura, validade e versão
    A-->>C: 200
```

O token tem três partes: cabeçalho, dados e **assinatura**. Ele é assinado, **não cifrado**: qualquer um lê os dados, mas não consegue alterá-los sem a chave.

| Campo | Significado |
| --- | --- |
| `sub` | Identificador do usuário |
| `iat` / `exp` | Criação e vencimento |
| `auth_time` | Quando houve o login com senha |
| `ver` | Versão das credenciais |

Na verificação, o algoritmo é fixado pelo servidor e os cinco campos são obrigatórios. Token forjado, sem assinatura (`alg=none`), vencido ou incompleto recebe `401`.

## Vida do token

- vale 30 minutos;
- `POST /auth/refresh_token` troca por um novo, até 8 horas depois do login;
- atualizar a conta aumenta `token_version` e derruba os tokens antigos;
- remover o usuário também os invalida.

## Proteções contra ataques comuns

| Risco | Proteção |
| --- | --- |
| Ver dados de outra pessoa | Toda consulta filtra pelo dono |
| Descobrir quem tem conta pelo login | Mesma mensagem e mesmo tempo de hash |
| SQL injection | Consultas parametrizadas pelo ORM |
| Entrada gigante | Limites nos schemas |
| Segredo vazado | `.env` fora do git e da imagem; `SecretStr`; erros sem valores |
| Senha devolvida em erro | `422` não repete o que foi enviado |

## Limites conhecidos

Saber o que **não** está protegido também é parte da segurança:

- o dono do navegador sempre vê o próprio token no DevTools;
- não há HTTPS (seria necessário um proxy com TLS para publicar);
- não há limite de tentativas de login;
- o `409` no cadastro revela que um e-mail já existe;
- usuários logados podem listar os e-mails cadastrados.
