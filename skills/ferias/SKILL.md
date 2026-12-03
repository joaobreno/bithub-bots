---
name: Férias
description: Sugira datas de férias no Brasil chamando a ferramenta optimize_vacation do Plan Holiday (http://vacations.plan.net.dev.fpf/mcp) no shell local, pela VPN da FPF, para emendar fins de semana e feriados; use quando perguntarem quando tirar férias, quantos dias de folga uma janela rende ou como emendar feriado.
---

# Férias

Sugere quando tirar férias no Brasil para folgar o máximo possível. A skill só consulta; não grava nada.

## Chamada local (obrigatório)

O servidor MCP está em `http://vacations.plan.net.dev.fpf/mcp`. Ele só é alcançável pela **VPN da FPF**, na rede da máquina do usuário.

Execute o HTTP **no shell local dessa máquina** (`curl.exe` no Windows, `curl` no macOS/Linux). Não use WebFetch, cliente HTTP de nuvem, proxy MCP hospedado nem outro caminho que saia de fora da máquina do usuário. Sem a VPN, a chamada não conecta, e repetir por outro caminho não resolve.

Se a chamada falhar por DNS, timeout, conexão recusada ou HTTP 421, pare e diga para conectar a VPN da FPF. Não invente datas.

## A tool

Uma tool: `optimize_vacation`. Transporte Streamable HTTP sem sessão, resposta JSON.

Parâmetros:

| Campo | Obrigatório | Regra |
|---|---|---|
| `calendar_days` | sim | Inteiro de 1 a 30. Conta sábado, domingo e feriado |
| `period_start` | sim | `AAAA-MM-DD`. Primeiro dia em que as férias podem começar |
| `period_end` | sim | `AAAA-MM-DD`, inclusive. No máximo 366 dias e tem de caber `calendar_days` |
| `state_code` | não | Sigla da UF, ex.: `AM`. Sem ela, só feriados nacionais |
| `city_ibge_code` | não | Código IBGE de 7 dígitos. Exige `state_code` da UF do município |

Feriados nacionais entram sempre, inclusive Carnaval (segunda e terça), Sexta-feira Santa e Corpus Christi. Feriado estadual só existe para **AM** (Elevação do Amazonas, 5/9) e **MA** (Adesão do Maranhão, 28/7). Feriado municipal só para **Manaus** (`AM`, `1302603`: aniversário em 24/10 e Nossa Senhora da Conceição em 8/12) e **São Luís** (`MA`, `2111300`: aniversário em 8/9). Outra UF ou cidade não dá erro: o resultado fica só com os nacionais (e o estadual, se for AM ou MA). Diga isso quando o usuário pedir outra localidade.

Pergunte a cidade antes de chamar. Se o usuário não souber ou pedir para seguir, use Manaus: `state_code` `AM` e `city_ibge_code` `1302603`, e avise que foi esse o calendário. Se disser só o estado, mande `state_code` e omita a cidade.

Não chame a tool sem saber quantos dias corridos e qual período. "Esse ano" é 1/1 a 31/12 do ano corrente. "A partir de hoje" usa a data de hoje em `period_start`.

## Pedido

Substitua os argumentos. Mantenha a URL, os headers e o método. O header `Host` sai da URL; não troque por `localhost`.

```bash
curl.exe -sS "http://vacations.plan.net.dev.fpf/mcp" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -H "MCP-Protocol-Version: 2025-11-25" \
  --data-binary "{\"jsonrpc\":\"2.0\",\"id\":1,\"method\":\"tools/call\",\"params\":{\"name\":\"optimize_vacation\",\"arguments\":{\"calendar_days\":10,\"period_start\":\"2026-01-01\",\"period_end\":\"2026-12-31\",\"state_code\":\"AM\",\"city_ibge_code\":1302603}}}"
```

Não faça `initialize`. A tool responde direto. Leia `result.structuredContent` quando existir; senão, o JSON em `result.content[0].text`.

## Como ler a resposta

Até 3 opções sem sobreposição, `rank` 1 na melhor. Ordem: maior folga total; no empate, menos dias úteis gastos; depois, a janela mais cedo.

- `window`: o que gasta de férias (`start`, `end`, `calendar_days`, `business_days_used`)
- `rest_period`: a folga real, já com as pontas (`total_days`, `bonus_days`, `weekend_days`, `holiday_days`)
- `bonus_days` não gastam férias e podem cair fora do período pedido; a `window`, nunca
- `calendar`: dia a dia. `marker` `vacation` ou `bonus`. `day_type` `business`, `weekend` ou `holiday` (com `holiday.name` e `holiday.scope`: `national`, `state` ou `city`)

Responda em português. Para cada opção: datas da janela, dias úteis gastos, início e fim da folga, total e de onde veio o bônus (fim de semana ou nome do feriado). Não despeje o `calendar` inteiro, a menos que peçam o dia a dia. Guarde `window`, `rest_period` e os feriados do `calendar` da opção escolhida: a habilidade imagem de férias usa esses dados para gerar o PNG.

## Erros

`result.isError` true. O texto traz `code: mensagem`, com a mensagem em português. Corrija o pedido quando o código disser o que ajustar e chame de novo, na mesma máquina:

| `code` | Ajuste |
|---|---|
| `period_shorter_than_window` | Alargar o período ou reduzir `calendar_days` |
| `period_too_long` | Período de no máximo 366 dias |
| `state_required_for_city` | Mandar `state_code` junto com a cidade |
| `city_state_mismatch` | UF do município |
| `state_not_found` / `city_not_found` | Sigla ou IBGE inexistente |
| `calendar_not_materialized` | Ano fora do calendário carregado (2025–2030); não invente o ano |

Validação (`calendar_days` fora de 1–30, `period_end` antes de `period_start`, `state_code` com tamanho errado) vem na mesma mensagem da tool. Mostre a mensagem e o que foi corrigido. Não troque a tool por outra API.
