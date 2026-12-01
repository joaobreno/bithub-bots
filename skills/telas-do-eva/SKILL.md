---
name: Telas do EVA
description: Consulte o mapa das telas, rotas e controles do EVA da FPF no perfil de colaborador (dashboard, feedbacks, relatórios e desenvolvimento individual), com o que já foi inspecionado e o que ainda não foi verificado, antes de supor uma rota ou um controle.
---

# Telas do EVA

Mapa feito pela interface do EVA v0.10.3, no perfil de colaborador, sem gravar nada e sem documentação de API. **Inspecionado**: tela ou controle aberto. **Identificado**: só o rótulo foi visto. **Restrito**: o EVA recusou o acesso. Um controle visto não prova que a gravação funciona. A interface muda: confirme na tela antes de agir.

## Acesso

| Tela | Estado | Notas |
| --- | --- | --- |
| `/auth/login` | Inspecionado | E-mail e senha, ou Microsoft. A sessão do navegador é reaproveitada. |
| `/dashboard` | Inspecionado | Pendências, avaliações, status do PDI, metas bloqueadas ou atrasadas, campanhas, histórico recente, distribuição do plano e próximos ciclos. |
| Busca no cabeçalho | Inspecionado | Acha telas, relatórios, carreira e configurações, inclusive módulos sem permissão. Use para achar entradas pelo nome, sem inventar rotas. |
| Menu do perfil | Identificado | Conta e Sair. Não troque de perfil nem saia para fazer uma consulta. |

## Feedbacks

| Tela | Estado | Notas |
| --- | --- | --- |
| `/evaluations/available` | Inspecionado | Disponíveis: período, Nome, Tipo, limpar filtros e ordem. |
| `/evaluations/closed` | Inspecionado | Encerrados: mesmos filtros, paginação e itens por página. Cards com ciclo, período, time, progresso, questões, papel e respostas. |
| `/evaluations/not_started` | Inspecionado | Próximos ciclos, com os mesmos filtros. |
| Formulário de resposta | Não verificado | Questões, escalas, rascunho e envio ainda não inspecionados: descubra na hora. |

O filtro Nome busca por nome, time, responsável, editor ou membro. O parâmetro `source=status-badge` não é necessário.

## Relatórios

| Tela | Estado | Notas |
| --- | --- | --- |
| `/reports/finished` | Inspecionado | Período, Nome, Tipo, Time, ordem e paginação; cards com cobertura de respostas. |
| `/reports/finished/<id>` | Inspecionado | Abas Resumo, Progresso, Geral, Individual, Pontos de melhoria e Evolução. Botão Imprimir. |

Pegue o id do relatório no card real. Cobertura de respostas e média de desempenho são métricas diferentes; resultado agregado e individual não se equivalem. Em Individual, o seletor Membro pode vir desabilitado. Em Pontos de melhoria, preserve sentido e confidencialidade ao resumir.

## Desenvolvimento individual

`/development` é o destino dos atalhos de PDI do dashboard. `<membro>` e `<plano>` são ids lidos na tela.

| Tela | Estado | Notas |
| --- | --- | --- |
| `/development/<membro>/pdi` | Inspecionado | Meus PDIs: planos, período, status e contagens. Botões Acompanhar evolução e Iniciar novo PDI. |
| `/development/<membro>/pdi/<plano>` | Inspecionado | PDI em execução: progresso, filtro por objetivo, objetivos e metas expansíveis, prazos e ações com detalhes. |
| Ações do PDI | Inspecionado | Imprimir relatório de objetivos, metas e ações (impressão não executada). |
| Ações da ação → Registrar check-in | Inspecionado | Estados Não iniciado, Em andamento, Bloqueado e Concluído; Resumo, Progresso da execução (%), data e opções adicionais. |
| Mais opções | Inspecionado | Bloqueio, Nota, Evidência e Link da evidência; Ver histórico, Cancelar e Salvar atualização. Resumo é obrigatório ao registrar progresso. |
| `/development/<membro>/report` | Inspecionado | Meu acompanhamento de PDI, distribuição por categoria, planos e Imprimir. |
| Iniciar novo PDI | Identificado | Assistente, campos e publicação não verificados. |

Percentual de execução, medição de meta e contagem de ações concluídas são informações diferentes.

## Fora do perfil de colaborador

Gerenciar feedbacks e Perfis de carreira retornam `/unauthorized`. Matriz de carreira, Relatórios em andamento e Relatório por colaborador só foram vistos na busca. Não prometa automações de gestor, RH ou administração.
