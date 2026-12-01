---
name: Desenho de delegação
description: Desenhe ou revise como um bot divide trabalho com outros no Bithub, com descrições que funcionam como contrato de roteamento, cadeia que parte do chat principal, contexto mínimo, modo Ao delegar coerente e sem sobreposição, ciclos ou repasses que o Bithub não permite.
---

# Desenho de delegação

A delegação vale a pena quando outro bot faz uma parte melhor ou mais barato. Ela custa uma consulta à lista de bots, uma mensagem com contexto e a espera pela resposta. Delegar o que o próprio bot faria igual é desperdício.

## Como o Bithub delega

- `bithub_agent_profiles` lista nome, descrição e se há conversa de cada bot. A descrição é o que os outros bots leem para decidir delegar.
- `bithub_delegate` põe a tarefa na fila do destinatário; `bithub_delegation_status` acompanha. Repetições usam o mesmo `requestId`.
- Só o chat principal delega. Um bot que recebeu uma tarefa por delegação não pode repassá-la. Cadeias de vários passos partem de um coordenador no chat principal.
- O campo Ao delegar define o modo. Com "esperar a resposta", o bot aguarda o resultado no mesmo turno, o que serve quando a resposta final depende dele. Com "seguir sem esperar", o resultado volta pela fila depois, o que serve para tarefas paralelas ou longas.

## Revise

1. **Descrições**: cada bot tem uma descrição com o resultado e o escopo, que permite escolher sem ambiguidade. Duas descrições que servem para o mesmo pedido geram delegação errada; reescreva uma delas ou junte os bots.
2. **Gatilhos**: as instruções dizem quais partes vão para quem. "Delegue o que puder" não basta.
3. **Contexto**: a tarefa delegada leva o necessário, sem a conversa inteira: objetivo, entradas, formato da resposta e prazo.
4. **Repasse**: nenhuma instrução manda um bot delegado delegar de novo. Se a cadeia precisa de três bots, o coordenador chama os três.
5. **Ciclos**: A não delega para B que delega para A.
6. **Modo**: Ao delegar combina com o uso. Quem precisa citar o resultado na resposta espera; quem só dispara trabalho segue.
7. **Custo**: a regra obrigatória faz o bot consultar a lista antes de cada tarefa. Mantenha a lista enxuta, com descrições claras e sem bots parados que confundam a escolha.
8. **Falha**: o bot sabe o que fazer quando a delegação falha ou o destinatário não existe (executar ele mesmo ou avisar).

## Entrega

Um mapa curto (quem delega o quê para quem, em que modo), os problemas encontrados com evidência, e as descrições ou trechos de instrução reescritos.
