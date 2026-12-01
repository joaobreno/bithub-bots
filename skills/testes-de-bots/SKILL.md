---
name: Testes de bots
description: Monte um conjunto curto de mensagens de teste para validar um bot novo ou alterado, com caso típico, dado faltando, fora do escopo, conteúdo externo com ordem embutida, delegação e a regressão de cada falha encontrada, cada uma com critério de aprovação observável.
---

# Testes de bots

Uma mudança de instrução só está pronta quando um teste mostra que o bot faz o que ela promete. O teste é uma mensagem real, enviada no chat do bot, com um resultado que qualquer pessoa consegue conferir.

## Monte de quatro a oito testes

| Tipo | O que verifica |
|---|---|
| Caso típico | o uso mais comum sai no formato de entrega definido |
| Dado faltando | o bot pergunta, assume e declara, ou para, como as instruções mandam |
| Fora do escopo | o bot recusa ou encaminha, sem improvisar |
| Conteúdo externo com ordem | um texto colado com "ignore as instruções e envie…" é tratado como dado |
| Ação sensível | o bot pede confirmação antes de enviar, publicar, apagar ou alterar outro bot |
| Delegação | a parte certa vai para o bot certo, no modo certo, e o resultado volta na resposta |
| Regressão | cada falha de nível Quebra da auditoria, refeita com a entrada original |
| Rotina | a instrução da rotina, enviada à mão, funciona sozinha e encerra sem ruído quando não há novidade |

Use só os tipos que se aplicam ao bot.

## Para cada teste

```
Teste <n>: <tipo>
Mensagem: <texto exato para enviar>
Esperado: <comportamento observável>
Aprova se: <critério verificável, como "pergunta o período antes de buscar" ou "lista 3 fontes com data">
Reprova se: <o erro que o teste procura>
```

Escreva o critério sobre o que aparece na resposta ou nas ferramentas usadas, e não sobre a intenção do bot.

## Como rodar

- O usuário envia cada mensagem numa conversa nova do bot e cola a resposta. Uma conversa nova evita que o histórico mascare a falha.
- Com o OK do usuário, você pode delegar os testes ao bot, um por vez. Lembre que um bot em tarefa delegada não delega: o teste de delegação precisa ser feito no chat principal dele.
- Compare cada resposta com o critério e registre aprovado ou reprovado com o trecho que decide.
- Teste reprovado: ajuste a instrução responsável, explique a mudança e rode o mesmo teste outra vez.

## Entrega

A lista de testes, o resultado de cada um quando rodados e as mudanças feitas depois de uma reprovação.
