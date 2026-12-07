# OpenCode — Guia Rápido de Comandos

Lista dos comandos do OpenCode, organizada por tipo, com um exemplo e uma explicação simples do que cada um faz.

## 1. Para abrir o OpenCode

| Comando | Exemplo | O que faz (simples) |
|---|---|---|
| `opencode` | `opencode` | Abre a tela principal (TUI) na pasta atual para você conversar com a IA. |
| `opencode <pasta>` | `opencode ~/code/meu-projeto` | Abre o OpenCode já trabalhando dentro de outra pasta. |
| `opencode mini` | `opencode mini` | Abre uma versão "enxuta" da interface, sem tela cheia. |

## 2. Comandos de terminal (CLI)

| Comando | Exemplo | O que faz (simples) |
|---|---|---|
| `run` | `opencode run "Explique este repositório"` | Faz uma pergunta e mostra a resposta no terminal, sem abrir a interface. Ótimo para scripts. |
| `run --model` | `opencode run --model anthropic/claude-sonnet-5-5 "Refatore parseToken"` | Igual ao anterior, mas escolhendo qual modelo de IA usar. |
| `run --continue` | `opencode run --continue "Agora trate o caso expirado"` | Continua a última conversa em vez de começar do zero. |
| `run --file` | `opencode run --file src/server.ts "Revise este arquivo"` | Anexa arquivos à pergunta. |
| `run --format json` | `opencode run --format json "Liste os TODOs"` | Devolve a resposta em JSON, para outros programas lerem. |
| `session list` | `opencode session list` | Mostra a lista das suas conversas (sessões) salvas. |
| `session export` | `opencode session export ses_4f2a1c` | Exporta uma conversa para um arquivo. |
| `session delete` | `opencode session delete ses_9c1b08` | Apaga uma conversa. |
| `auth login` | `opencode auth login anthropic` | Conecta sua conta/chave de um provedor de IA. |
| `auth list` | `opencode auth list` | Mostra quais provedores já estão conectados. |
| `auth logout` | `opencode auth logout anthropic work` | Desconecta uma conta. |
| `models` | `opencode models` | Lista todos os modelos de IA disponíveis. |
| `mcp list` | `opencode mcp list` | Lista os servidores MCP (integrações extras) configurados. |
| `mcp add` | `opencode mcp add context7 --url https://mcp.context7.com/mcp` | Adiciona uma integração/servidor MCP. |
| `mcp auth` | `opencode mcp auth sentry` | Faz login num servidor MCP que exige autenticação. |
| `plugin list` | `opencode plugin list` | Lista os plugins instalados. |
| `plugin add` | `opencode plugin add @example/opencode-tui` | Instala um plugin. |
| `plugin update` | `opencode plugin update` | Atualiza os plugins. |
| `stats` | `opencode stats --days 7` | Mostra estatísticas de uso (quanto você usou nos últimos 7 dias). |
| `serve` | `opencode serve --port 4096` | Liga o servidor do OpenCode manualmente (útil em servidor remoto). |
| `pair` | `opencode pair` | Gera um link/QR code para abrir a interface web no navegador ou celular. |
| `service status` | `opencode service status` | Mostra se o "motor" do OpenCode em segundo plano está funcionando. |
| `service restart` | `opencode service restart` | Reinicia esse motor quando algo trava. |
| `reload` | `opencode reload` | Recarrega as configurações sem reiniciar tudo. |
| `api` | `opencode api GET /api/session` | Faz uma chamada direta à API do servidor (para uso avançado). |
| `acp` | `opencode acp` | Liga o OpenCode dentro de editores compatíveis (ex.: Zed). |
| `debug paths` | `opencode debug paths db` | Mostra onde ficam os arquivos internos (banco de dados, logs etc.). |
| `upgrade` | `opencode upgrade` | Atualiza o OpenCode para a versão mais nova. |
| `uninstall` | `opencode uninstall --dry-run` | Desinstala o OpenCode (o `--dry-run` só mostra o que seria removido). |

> Dica: **qualquer** comando aceita `--help` no final, por exemplo `opencode run --help`, para ver todas as opções.

## 3. Comandos dentro da interface (começam com `/`)

| Comando | Exemplo | O que faz (simples) |
|---|---|---|
| `/connect` | `/connect` | Conecta um provedor de IA (abre o assistente de login). |
| `/models` | `/models` | Escolhe qual modelo de IA usar. |
| `/agents` | `/agents` | Escolhe qual "agente" (modo de trabalho) usar. |
| `/new` | `/new` | Começa uma conversa nova. |
| `/sessions` | `/sessions` | Volta para uma conversa antiga. |
| `/undo` | `/undo` | Desfaz a última mensagem e o que foi feito depois dela. |
| `/redo` | `/redo` | Refaz o que você desfez. |
| `/editor` | `/editor` | Abre seu editor de texto para escrever a mensagem com calma. |
| `/themes` | `/themes` | Troca o tema/visual da interface. |
| `/btw` | `/btw por que o teste falhou?` | Faz uma pergunta rápida sobre a conversa sem "sujar" o histórico. |
| `/compact` | `/compact` | Resume/encurta a conversa para liberar espaço de contexto. |
| `/mcps` | `/mcps` | Gerencia as integrações MCP conectadas. |
| `/highlights` | `/highlights` | Mostra as novidades da versão atual. |

> Digite apenas `/` no campo de mensagem para ver a lista completa de comandos disponíveis na hora.

## 4. Truques úteis dentro do chat

| Truque | Exemplo | O que faz (simples) |
|---|---|---|
| `@` | `Revise @src/auth.ts` | Anexa um arquivo à conversa. |
| `@arquivo#linhas` | `Explique @src/auth.ts#20-45` | Anexa só um trecho específico do arquivo. |
| `!` | `!git status` | Roda um comando de terminal sem sair do OpenCode. |

## Resumo

- `opencode` abre a interface.
- `opencode run` responde direto no terminal.
- `opencode session/auth/models` cuidam de conversas e contas.
- Comandos com `/` são usados dentro da própria interface.
