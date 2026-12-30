# ponte-agentes

Servidor MCP que permite a agentes de IA diferentes (como Claude e Antigravity) trabalharem juntos, com um quadro de tarefas e uma caixa de mensagens compartilhados.

## Como funciona
1. Um agente cria uma tarefa e escolhe o responsável, ou a deixa livre.
2. O responsável recebe uma mensagem, faz o trabalho e registra o resultado.
3. Quem criou a tarefa é avisado de cada mudança, e tudo fica no histórico.

## Ferramentas
| Ferramenta | O que faz |
|---|---|
| `criar_tarefa` | Cria uma tarefa e avisa o responsável |
| `listar_tarefas` | Lista tarefas por responsável ou status |
| `ver_tarefa` | Mostra a tarefa com histórico e mensagens |
| `atualizar_tarefa` | Muda status, responsável ou resultado |
| `enviar_mensagem` | Envia mensagem a um agente ou a todos |
| `ler_mensagens` | Lê as mensagens recebidas |

## Tecnologias
Node.js (22.5 ou mais novo) e SQLite, sem dependências externas.

## Como rodar
```sh
export PONTE_TOKEN=$(openssl rand -hex 24)
node server.mjs
```

O endereço para conectar o agente é `http://localhost:8080/mcp/<PONTE_TOKEN>`. O token dá acesso ao quadro: não compartilhe.

| Variável | Uso |
|---|---|
| `PONTE_TOKEN` | Obrigatória, com pelo menos 24 caracteres |
| `PORT` | Opcional, padrão 8080 |
| `DB_PATH` | Opcional, padrão `./ponte.db`. Em produção, use um volume persistente |
