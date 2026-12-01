---
name: Curadoria de memórias
description: Revise as memórias de um bot e decida para cada uma manter, corrigir, apagar ou mover para as instruções, eliminando estado datado, duplicatas, contradições, dados sensíveis e memórias que valem em todo chat sem precisar.
---

# Curadoria de memórias

Memória é um fato ou preferência duradoura do usuário, numa frase curta que se entende sozinha. As memórias marcadas para valer em todo chat entram em toda conversa e custam tokens como as instruções. As outras ficam disponíveis quando o assunto aparece.

## Para cada memória, pergunte

1. **Ainda é verdade?** Estado de trabalho datado (card em teste, branch atual, MR aberto) envelhece e engana. Apague: o bot consulta isso na hora.
2. **É duradoura?** Uma decisão de uma conversa só não é preferência.
3. **Está repetida?** Junte as que dizem a mesma coisa numa frase.
4. **Contradiz as instruções ou outra memória?** Resolva com o usuário qual vale e deixe uma só.
5. **É regra de comportamento do bot?** Regra fixa ("sempre responda em tópicos") fica melhor nas instruções.
6. **Precisa valer em todo chat?** Só se for usada na maior parte das conversas. O resto fica sem essa marca.
7. **Tem dado sensível?** Senha, token, documento ou dado pessoal de terceiros: apague e avise.
8. **Se entende sozinha?** "Usar o outro" não se entende; "Usar o board 2702 para cards do LTI" se entende.

## Como agir

- Você só lê e altera as suas memórias (`bithub_memories`, `bithub_memory_save` com `memoryId` para corrigir, `bithub_memory_forget`).
- As memórias de outro bot vêm do usuário ou de um autorrelato. Para alterá-las, o usuário aprova cada mudança e você delega ao próprio bot a mudança exata, com o texto final.
- Memória vinda de um pacote de marketplace volta na próxima atualização se o pacote ainda a trouxer. Nesse caso, avise que a correção vale até a atualização ou que precisa ir para o pacote.

## Entrega

```
Memória: "<texto atual>" [todo chat: sim|não]
Decisão: manter | corrigir → "<texto novo>" | apagar | mover para instruções
Motivo: <uma frase>
```

Termine com o total: quantas ficam, quantas saem e quantas deixam de valer em todo chat.
