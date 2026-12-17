# Lições aprendidas

## Como o projeto evoluiu

1. Ferramentas: Ruff, Pytest, cobertura e Taskipy
2. Pacote `app/` e separação em camadas
3. Filtros em um schema
4. Configuração por ambiente
5. PostgreSQL com ORM e migrações
6. Usuários, JWT e tarefas por dono
7. Código assíncrono
8. Docker Compose e testes no PostgreSQL

Cada etapa foi uma issue, uma branch, um pull request e testes antes do merge: `feature → development → main`.

## Problemas reais

| Problema | Causa | Solução |
| --- | --- | --- |
| Ordenação por data instável nos testes | O SQLite registra a hora só até os segundos | Datas controladas nos testes e, depois, PostgreSQL |
| Trocar as tags podia repetir a chave primária | As novas usam as mesmas posições das antigas | Limpar, `flush` e só então gravar |
| Mudar só as tags não atualizava a data | O `onupdate` olha a linha da tarefa | Definir `data_atualizacao` no service |
| A senha voltava no erro `422` | A resposta padrão repete a entrada | Tratador próprio de validação |
| Token renovável para sempre | A renovação não tinha limite | `auth_time` e sessão de 8 horas |
| Falha no banco async no Windows | `ProactorEventLoop` | `SelectorEventLoop` |
| Número de página gigante causaria erro 500 | Estouro no `OFFSET` | Teto para `pagina` |

## O que levar para o próximo projeto

- **Testes antes de refatorar:** eles mostraram que o contrato da API continuava igual.
- **Teste verde não prova que a mudança foi feita.** A conversão para async chegou a ser dada como pronta sem estar no código: os testes passavam na versão antiga. Conferir o `diff` antes de fechar a tarefa resolveu.
- **Testar no ambiente real** revela problemas que o banco de teste esconde.
- **Segurança é por camadas:** validação, banco, autorização e logs.
- **Documentar os limites** é tão importante quanto documentar o que funciona.

## Próximos passos possíveis

- Limite de tentativas de login
- HTTPS com um proxy
- Integração contínua rodando os testes a cada pull request
- `PATCH` para atualização parcial
