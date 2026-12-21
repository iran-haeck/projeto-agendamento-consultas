# Etapa 1 — Identificação de Riscos

## Objetivo

Identificar os principais riscos associados ao desenvolvimento do aplicativo móvel para agendamento de consultas médicas, considerando os aspectos técnicos, organizacionais e gerenciais descritos no contexto do projeto.

## Resultados obtidos

| ID | Risco identificado | Descrição | Contexto de ocorrência | Origem |
|---|---|---|---|---|
| R01 | Instabilidade da integração com o prontuário médico | A comunicação com o sistema externo pode falhar ou apresentar comportamento imprevisível durante o desenvolvimento e a operação da integração. | Pode ocorrer durante chamadas à API do prontuário, especialmente diante da instabilidade já observada no sistema externo. | Direto do cenário |
| R02 | Mudanças incompatíveis no sistema externo | Alterações recentes no sistema de prontuário podem modificar contratos ou comportamentos esperados pela integração. | Pode ocorrer quando o sistema externo altera respostas, regras ou interfaces utilizadas pelo aplicativo. | Direto do cenário |
| R03 | Dependência crítica do sistema externo | A indisponibilidade ou o atraso na disponibilidade da integração externa pode impedir a conclusão de funcionalidades ou da entrega que dependem dela. | Pode ocorrer em qualquer atividade que dependa do prontuário médico, considerando que essa integração é indispensável ao projeto. | Direto do cenário |
| R04 | Retrabalho por alteração de requisitos | Novas validações e regras de negócio no fluxo de agendamento podem exigir ajustes em funcionalidades já desenvolvidas ou em partes ainda em progresso. | Pode ocorrer quando os stakeholders solicitam mudanças que não estejam plenamente refletidas no desenvolvimento atual. | Direto do cenário |
| R05 | Sobrecarga da equipe de desenvolvimento | O aumento da carga de trabalho pode dificultar a execução simultânea das tarefas e comprometer o cumprimento dos prazos inicialmente estimados. | Pode ocorrer diante da combinação entre desenvolvimento em andamento, alterações de requisitos e desafios de integração. | Direto do cenário |
| R06 | Conclusão parcial das funcionalidades | A coexistência de funcionalidades implementadas e outras em progresso pode dificultar a identificação de lacunas, dependências não resolvidas e expectativas de entrega. | Pode ocorrer durante a integração entre módulos já desenvolvidos e funcionalidades ainda não concluídas. | Direto do cenário |
| R07 | Gargalo no processo de testes | A equipe possui somente um profissional responsável pelos testes, podendo haver concentração da validação em uma única pessoa. | Pode ocorrer em fases de maior volume de mudanças, correções ou validações simultâneas. | Inferência baseada na composição da equipe |
| R08 | Regressões durante mudanças no fluxo de agendamento | Alterações nas validações e nas regras de negócio podem afetar comportamentos existentes relacionados ao cadastro, à agenda ou ao agendamento. | Pode ocorrer quando os requisitos de agendamento forem modificados sem validação adequada das funcionalidades relacionadas. | Inferência |
| R09 | Falhas na gestão de conflitos de agenda | O agendamento pode permitir horários indisponíveis, duplicidade ou divergências entre a disponibilidade médica e a agenda registrada no aplicativo. | Pode ocorrer durante o uso das funcionalidades de gestão da agenda médica e de agendamento de consultas. | Inferência associada às funcionalidades previstas |
| R10 | Dificuldade de consistência entre os dados do aplicativo e do prontuário | Divergências podem surgir entre registros tratados pelo aplicativo e informações mantidas no sistema externo de prontuário. | Pode ocorrer no envio, recebimento ou atualização de dados por meio da integração externa. | Inferência associada à integração prevista |
| R11 | Falhas na entrega das notificações | Notificações esperadas podem não chegar ao usuário ou chegar de forma incorreta. | Pode ocorrer durante o envio de confirmações, lembretes ou alterações relacionadas às consultas. | Inferência associada à funcionalidade prevista |
| R12 | Risco de exposição inadequada de dados médicos | Informações relacionadas a usuários e prontuários podem ser tratadas ou expostas sem controles suficientes. | Pode ocorrer no cadastro de usuários, no agendamento e na troca de dados com o sistema externo. | Inferência associada ao domínio do projeto |

## Considerações adicionais

A classificação dos riscos acima distingue informações explicitamente presentes no contexto acadêmico de possibilidades técnicas geradas a partir das funcionalidades e da composição da equipe descritas. Não foram atribuídos níveis de probabilidade, impacto, prioridade ou ações de mitigação.
