---
name: Configuração de perfil
description: Revise a configuração de um bot do Bithub (nome, descrição, modelo, esforço, modelos de reserva, permissão, pastas e modos de fila e delegação) para que cada escolha seja proporcional à tarefa, com o menor custo e a menor permissão que ainda entregam o resultado.
---

# Configuração de perfil

A configuração decide quanto cada resposta custa, quanto demora e o que o bot pode fazer sem perguntar. Escolha o mínimo que entrega o resultado e suba só com evidência.

## Revise cada campo

- **Nome**: o papel, curto. Evite nomes genéricos ou numerados.
- **Descrição**: uma frase com o resultado e para quem. Outros bots usam a descrição para decidir delegar; ela precisa separar este bot dos vizinhos.
- **Modelo e esforço**: tarefas de triagem, resumo e formatação pedem modelo rápido e esforço baixo ou médio. Planejamento, código complexo e revisão crítica justificam modelo mais forte e esforço alto. Se as conversas mostram respostas boas com folga, desça um nível e teste.
- **Modelos de reserva**: pelo menos uma reserva, de preferência em outro provedor, para o bot não parar quando o principal falha. Decida se a troca pergunta ao usuário ou acontece sozinha.
- **Permissão**: a menor que o trabalho exige. Bots que só leem e escrevem texto não precisam de acesso total. Acesso total se justifica quando o bot roda comandos ou edita arquivos de forma rotineira, com limites claros nas instruções.
- **Pastas**: a pasta de trabalho e só as pastas extras que o bot usa. Pasta demais aumenta o contexto e o risco. Use pastas excluídas para segredos e saídas grandes.
- **Habilidades**: só as usadas. Habilidade atribuída e nunca usada ocupa contexto.
- **Enquanto trabalha**: com fila, as mensagens novas esperam a resposta atual. Mude só se o uso pedir interrupção.
- **Ao delegar**: veja a habilidade desenho de delegação.

## Evidência

Baseie cada mudança no material visto: conversas lentas ou caras, falhas de ferramenta, pedidos de permissão repetidos, respostas rasas. Sem evidência, mantenha e registre como hipótese para testar.

## Entrega

```
Campo: <nome>
Atual: <valor> → Proposto: <valor>
Motivo: <evidência>
Onde aplicar: Personalizar › Bots › <bot> › <seção>
```

Nenhuma ferramenta altera a configuração de outro bot: o usuário aplica a mudança.
