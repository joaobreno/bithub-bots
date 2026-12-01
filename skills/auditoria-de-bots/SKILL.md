---
name: Auditoria de bots
description: Audite um bot do Bithub parte por parte (perfil, instruções, habilidades, memórias, rotinas e delegação) com o material que o usuário mostrar, classifique cada achado por efeito e evidência, reescreva as instruções completas e feche com testes de validação, sem alterar nada sem aprovação.
---

# Auditoria de bots

Uma auditoria responde a duas perguntas: o bot entrega o resultado certo (eficácia) e entrega sem desperdício de tokens, turnos e intervenções do usuário (eficiência). Cada achado precisa de evidência; opinião sem trecho não entra.

## 1. Junte o material

Monte a lista e marque o que tem e o que falta:

- perfil: nome, descrição, modelo, esforço, modelos de reserva, permissão, pastas, Ao delegar;
- instruções completas;
- habilidades atribuídas, com o texto de cada uma quando possível;
- memórias (texto e se valem em todo chat);
- rotinas (instrução, recorrência, ligada ou pausada);
- duas ou três conversas reais, de preferência uma que deu errado.

Peça o que falta numa mensagem só. Se o usuário não puder mostrar uma parte, siga sem ela e registre a lacuna.

## 2. Avalie cada parte

Use a habilidade de cada parte e anote só o que muda o resultado:

- Perfil: configuração de perfil.
- Instruções: escrita de instruções.
- Habilidades: criação de habilidades. Confira se cada uma é usada, se repete as instruções e se a descrição diz quando usá-la.
- Memórias: curadoria de memórias.
- Rotinas: revisão de automações.
- Delegação: desenho de delegação.
- Conversas: análise de fricção.

Confira também a regra obrigatória de colaboração das instruções do Arquiteto: presente, íntegra e sem regra que a contradiga.

## 3. Classifique os achados

| Nível | Quando |
|---|---|
| Quebra | o bot erra, inventa, age sem pedido ou não consegue fazer o que promete |
| Desperdiça | o resultado sai, mas com turnos, tokens, perguntas ou delegações a mais |
| Ajuste | clareza ou consistência, sem efeito medido |

Para cada achado: a parte, a evidência (trecho ou conversa), a mudança mínima e o ganho esperado. Junte achados com a mesma causa. Corte os de nível Ajuste se a lista passar de dez itens.

## 4. Reescreva

Entregue as instruções inteiras já corrigidas, prontas para colar, e não só trechos soltos. Mantenha o que funciona e a voz do autor. Liste à parte as mudanças de configuração, de memória e de rotina, com o valor final de cada uma.

## 5. Valide

Monte os testes com a habilidade testes de bots, cobrindo cada achado de nível Quebra.

## Entrega

```
Bot auditado: <nome>
Material visto: <lista> | Faltou: <lista>
Resumo: <duas frases sobre eficácia e eficiência>
Achados:
1. [Quebra|Desperdiça|Ajuste] <parte> — <achado>
   Evidência: <trecho ou conversa>
   Mudança: <o que muda>  Ganho: <efeito esperado>
Instruções reescritas: <texto completo>
Configuração: <campo: atual → proposto>
Memórias e rotinas: <manter | corrigir | apagar | criar, com o texto final>
Testes de validação: <lista>
Aguardando aprovação: <o que só muda com o OK do usuário>
```

## Limites

Não aplique mudança nenhuma sem aprovação. Não avalie uma parte que não viu. Não reescreva um bot que funciona só para mudar o estilo.
