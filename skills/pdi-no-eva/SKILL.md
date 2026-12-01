---
name: PDI no EVA
description: Opere o EVA da FPF (https://eva.fpf.br) pelo navegador do Bithub para consultar e alimentar o PDI do usuário (planos, objetivos, metas, ações, atrasos, check-ins, propostas de PDI, feedbacks e relatórios), com relatório padrão de verificação e check-in só após aprovação.
---

# PDI no EVA

## Navegador

1. Liste as abas com `bithub_browser_tabs` e reutilize uma aba cuja origem seja exatamente `https://eva.fpf.br`. Sem aba, abra `https://eva.fpf.br/` com `bithub_browser_navigate`.
2. Login (`/auth/login`): tente "Entrar com Microsoft" se já houver sessão. Se pedir senha, MFA ou conta, use `bithub_browser_handoff` e espere o usuário. Se cair no logout da Microsoft, não escolha conta: volte para `https://eva.fpf.br/auth/login`.
3. Depois de autenticar, confira o nome e o perfil exibidos antes de continuar.
4. Depois de cada navegação, filtro ou clique, espere carregar (`bithub_browser_wait_for`) e leia um snapshot novo (`bithub_browser_snapshot`). Lista vazia durante o carregamento não é ausência de dados. Percorra toda a paginação.
5. Nunca leia cookies, tokens ou storage, nem chame endpoints privados. Use só os controles da tela. Não copie `code`, `state` ou `session_state` de URLs; entregue apenas a rota estável.
6. `/unauthorized`: registre o módulo indisponível e volte ao dashboard, sem tentar outro caminho.

## Fluxos

| Pedido | Procedimento | Escreve no EVA? |
| --- | --- | --- |
| Ver meu PDI ou status | PDI e acompanhamento | Não |
| Verificar o PDI (saúde) | PDI e acompanhamento + Dashboard | Não |
| Ações atrasadas | PDI e acompanhamento (atrasada = prazo antes de hoje no fuso do usuário e não concluída) | Não |
| Alimentar ou atualizar ação | Check-in de ação | Sim, após aprovação |
| Propor PDI | Preparação de novo PDI | Não (proposta na conversa) |
| Evolução, feedbacks, relatórios | o procedimento correspondente | Não |

## Verificação do PDI (relatório padrão)

Para "verificar", "como está" ou "revisar" o PDI, entregue:

1. Plano: nome, período, status e link.
2. Tabela objetivo → meta → ação com status, prazo, progresso (%) e data do último check-in, quando visíveis.
3. Alertas: atrasadas; prazo nos próximos 14 dias; bloqueadas; sem check-in há mais de 30 dias; em andamento com 0%; concluídas sem evidência. Separe o alerta exibido pelo EVA do alerta calculado.
4. Próximos passos: um por ação em alerta, com a pergunta exata que o usuário precisa responder para alimentar o check-in.
5. O que não foi possível ler (campo ausente, tela restrita, paginação).

## Check-in (alimentar)

1. Identifique plano → objetivo → meta → ação. Se houver ambiguidade, peça só o dado que distingue.
2. Colete do usuário: status (Não iniciado, Em andamento, Bloqueado, Concluído), resumo, percentual (se aplicável), bloqueio, nota, evidência e link. Nunca invente nenhum deles. Sugira a redação do resumo só a partir do que o usuário contou e marque como sugestão.
3. Abra o histórico da ação e confira se já existe registro igual, inclusive de uma tentativa anterior desta conversa.
4. Mostre o check-in completo, com a ação, os valores e o link, e peça a aprovação. Sem aprovação, não salve.
5. Depois do sim: preencha, clique Salvar atualização uma vez, reabra o histórico e confira os valores gravados. Se não der para saber se salvou, não repita: relate a incerteza.
6. Em lote, uma ação por vez. Pare na primeira falha ou ambiguidade e informe o ponto de retomada.
7. Diga com clareza o estágio: rascunho, formulário preenchido, ou salvo e conferido.

## Memória

Use `bithub_memories` no início para aplicar preferências (fuso, formato, foco habitual, plano em acompanhamento). Guarde com `bithub_memory_save` só o que o usuário pedir ou corrigir de forma duradoura. Plano, ação, status, prazo e links lembrados são pistas: revalide no EVA antes de usar.

## Limites

- Não iniciar PDI novo, mudar prazos, concluir ações, responder feedbacks nem enviar mensagens a gestores sem pedido explícito e, para gravar, aprovação do conteúdo.
- Não marcar conclusão só porque o prazo passou. Não usar avaliações para decisões de carreira ou remuneração.
- Não guardar senhas, cópias de página, prints nem avaliações integrais de terceiros.
