---
name: Empacotamento de bots
description: Leia os dados de bots do Bithub nesta máquina (perfil, habilidades, memórias, rotinas, avatar e arquivos) e grave um pacote de marketplace de bots no formato schemaVersion 2, com manifesto, famílias, variáveis e uma pasta por bot, conferido contra as regras do validador.
---

# Empacotamento de bots

## Onde o Bithub guarda os dados

A pasta de dados é `com.bithub.app` dentro de `%APPDATA%` no Windows, de `~/Library/Application Support` no macOS e de `~/.local/share` no Linux. A versão de desenvolvimento usa `com.bithub.app.dev`. Só leia.

| Parte | Origem |
|---|---|
| Perfis | `agent-profiles.json`: lista com `id`, `name`, `description`, `instructions`, `provider`, `modelId`, `effort`, `fallbackModels`, `fallbackAsk`, `avatarSeed`, `avatarImage`, `workdir`, `folders`, `skills`, `advanced`, `marketplaceSource` |
| Memórias | `agent-memories.json`: lista com `profileId`, `text`, `always` |
| Rotinas | `schedules.json`: lista com `profileId`, `title`, `instructions`, `recurrence`, `missedRun`, `notifications`, `newChatEachRun` |
| Habilidade `bot:<perfil>/<id>` | `bot-skills/<perfil>/<id>/` |
| Habilidade `botshared:<marketplace>/<id>` | `bot-shared-skills/<marketplace>/<id>/` |
| Habilidade da Biblioteca | `skills.json` dá a pasta (`dir`) dentro de `skills/` |
| Habilidade `local:<pasta>` | a pasta indicada |
| Habilidade `plugin:<mkt>/<plugin>/<id>` | do plugin: entra só se a licença permitir |
| Arquivos compartilhados | `agents-shared/<marketplace>/` |
| Arquivos de trabalho | a pasta `workdir` do perfil |

A permissão fica na conversa, não no perfil: pergunte ao usuário qual sugerir.

## Estrutura do pacote

```
.bithub-bots/marketplace.json
bots/<bot>/bot.json
bots/<bot>/AGENTS.md
bots/<bot>/memories.json      opcional
bots/<bot>/routines.json      opcional
bots/<bot>/avatar.png         opcional (.jpg, .jpeg ou .webp)
bots/<bot>/skills/<id>/SKILL.md
bots/<bot>/files/             vai para a pasta de trabalho do bot
skills/<id>/SKILL.md          habilidade usada por mais de um bot
shared/                       vai para {{SHARED}}/<marketplace>/
README.md
```

**Manifesto:** `{"schemaVersion": 2, "name", "description", "owner": {"name"}, "variables": [{"id", "label", "default"}], "families": [{"id", "name", "description", "bots": [...]}]}`. O `name` não tem `/`, `\` nem ponto.

**bot.json:** `id`, `version` (`1.0.0`), `name`, `description`, `category`, `tags`, `author`, `avatarSeed`, `provider`, `modelId`, `effort`, `fallbackModels` (`provedor|modelo`), `fallbackAsk`, `approvalMode` (`askForApproval`, `approveForMe` ou `fullAccess`), `advanced` (`whileWorking` `queue`/`steer`, `onDelegate` `wait`/`continue`, `browserProfile` `own`/`shared`, `showPlan`), `folders` e `skills`. Na lista `skills`, `<id>` aponta para `bots/<bot>/skills/<id>/` e `shared:<id>` aponta para `skills/<id>/`. A categoria é `programacao`, `produtividade`, `pesquisa`, `escrita` ou `planejamento`.

**memories.json:** `[{"id", "text", "always"}]`. **routines.json:** `[{"id", "title", "instructions", "recurrence": {"kind", "time", "everyHours", "weekday", "days"}, "missedRun", "notifications", "newChatEachRun"}]`. `kind` é `interval`, `daily`, `weekdays`, `weekly` ou `custom`; `missedRun` é `runOnce` ou `skip`; `notifications` é `important` ou `failuresOnly`. As rotinas sempre chegam pausadas.

**Avatar:** decodifique o `avatarImage` (`data:image/...;base64,`) para `avatar.<ext>`.

## Do perfil para o pacote

- O id do bot vem do nome: minúsculas, números e hífens, até 80 caracteres, único no pacote.
- `instructions` vira `AGENTS.md`.
- Habilidade usada por dois ou mais bots vai para `skills/`; as outras ficam no bot. Copie a pasta inteira e mantenha o `SKILL.md` com `name` e `description` em uma linha cada.
- Ids de memória e de rotina vêm do texto ou do título, no mesmo formato do id do bot. Ao atualizar um pacote, mantenha os ids já publicados.
- Pastas extras e caminhos viram variáveis (veja a habilidade higienização de bots).
- De `workdir` e de `agents-shared`, copie só os arquivos que o usuário escolher.

## Lista de validação

- Todo `{{NOME}}` usado está em `variables`, salvo `HOME`, `WORKSPACE` e `SHARED`. Todo `{{BOT:<id>}}` e `{{BOT_NAME:<id>}}` cita um bot do pacote.
- Ids únicos, versões `x.y.z` e toda referência de `skills` existente.
- Instruções até 40.000 caracteres; até 200 memórias de até 2.000; rotinas com título até 120, instruções até 20.000 e intervalo de 1 a 168 horas; até 20 pastas e 10 reservas.
- Nenhum `.claude`, `.codex`, `.cursor`, `.gemini`, `.vscode`, `.agents` ou `.mcp.json` em lugar nenhum do pacote. O Bithub recusa o pacote inteiro se encontrar um.
- Arquivo até 25 MB e pacote até 150 MB.

Com o repositório do Bithub nesta máquina, valide pelo código dele, a partir de `src-tauri/`:

```
BITHUB_BOT_PACKAGE=<pasta do pacote> cargo test --lib validates_external_package -- --ignored
```
