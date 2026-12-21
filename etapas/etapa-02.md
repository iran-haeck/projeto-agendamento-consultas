# Etapa 2 — Análise dos Riscos

## Objetivo

Analisar qualitativamente os riscos registrados na Etapa 1, avaliando seus possíveis impactos, fatores condicionantes, probabilidade, impacto potencial e criticidade para o desenvolvimento e a entrega do aplicativo móvel de agendamento de consultas médicas.

## Resultados obtidos

| ID | Risco identificado | Possíveis impactos | Fatores condicionantes | Probabilidade | Impacto | Criticidade | Justificativa |
|---|---|---|---|---|---|---|---|
| R01 | Instabilidade da integração com o prontuário médico | Interrupção de chamadas à API, falhas no fluxo integrado e atraso na conclusão de funcionalidades dependentes do prontuário. | Evidências concretas de instabilidade, documentação pouco clara da API e mudanças no sistema externo. | Alta | Alto | Crítica | A probabilidade é elevada porque o próprio cenário informa que a instabilidade já ocorre, e o impacto é alto porque a integração é indispensável à entrega. |
| R02 | Mudanças incompatíveis no sistema externo | Necessidade de adequações na integração, falhas em operações e atraso na conclusão das funcionalidades dependentes. | Mudanças recentes no sistema externo e ausência de documentação clara. | Alta | Alto | Crítica | Há condições concretas favoráveis à ocorrência e o impacto pode bloquear a integração indispensável, tornando o risco crítico. |
| R03 | Dependência crítica do sistema externo | Interrupção ou atraso das atividades que dependem do prontuário e comprometimento da entrega do projeto. | Integração definida como indispensável e existência de instabilidades no sistema externo. | Média | Alto | Crítica | A indisponibilidade específica não foi quantificada, mas a dependência existente é suficiente para que um impedimento externo tenha efeito crítico na entrega. |
| R04 | Retrabalho por alteração de requisitos | Ajustes em código já desenvolvido, alterações nas validações e possível atraso no progresso de módulos em desenvolvimento. | Solicitação explícita de novas validações e regras de negócio no fluxo de agendamento. | Alta | Médio | Alta | A ocorrência é favorecida por alterações já solicitadas; o impacto pode ser relevante porque funcionalidades em andamento podem exigir revisão, embora não implique necessariamente o bloqueio integral da entrega. |
| R05 | Sobrecarga da equipe de desenvolvimento | Atraso no desenvolvimento, concentração excessiva de tarefas e dificuldade de manter a qualidade das entregas. | Equipe limitada a quatro desenvolvedores, carga de trabalho elevada e dificuldades já relatadas para cumprir prazos. | Alta | Alto | Crítica | Há evidência direta de sobrecarga no cenário e o impacto afeta simultaneamente prazo e qualidade, podendo comprometer gravemente a entrega. |
| R06 | Conclusão parcial das funcionalidades | Lacunas entre módulos, atrasos na integração final e dificuldades para confirmar o estado completo do produto. | Parte das funcionalidades já está implementada e outras permanecem em progresso. | Média | Alto | Alta | Como não se sabe exatamente o que está concluído, a condição é plausível. A conclusão parcial pode comprometer objetivos importantes da entrega, mas não caracteriza automaticamente uma condição inviabilizada. |
| R07 | Gargalo no processo de testes | Acúmulo de validações, atrasos na aprovação de alterações e menor capacidade de atender simultaneamente a testes e correções. | Um único profissional é responsável pelos testes e mudanças podem gerar volume adicional de validação. | Média | Médio | Alta | A concentração da atividade de teste é uma condição conhecida, enquanto o volume de trabalho adicional é uma inferência plausível; o impacto pode comprometer prazos relevantes sem invalidar a entrega. |
| R08 | Regressões durante mudanças no fluxo de agendamento | Perda de comportamentos existentes, falhas em telas ou regras já implementadas e necessidade de novas validações. | Alteração explícita de regras de negócio e possível presença de funcionalidades já desenvolvidas relacionadas ao agendamento. | Alta | Médio | Alta | As mudanças já solicitadas tornam regressões plausíveis. O impacto é relevante, mas fica limitado a parte das funcionalidades, não havendo evidência de que inviabilizará todo o projeto. |
| R09 | Falhas na gestão de conflitos de agenda | Agendamento em horários indisponíveis, inconsistência das agendas ou duplicidade de consultas. | Complexidade funcional inerente à gestão de agenda e ao agendamento, sem indicação de condições adicionais no cenário. | Média | Médio | Média | É um risco inferido a partir das funcionalidades previstas. Existem condições plausíveis de ocorrência, mas não há evidências específicas no contexto de falhas já existentes. |
| R10 | Dificuldade de consistência entre os dados do aplicativo e do prontuário | Divergências de registros, informações desatualizadas e falhas em processos que dependem de dados externos. | Comunicação prevista por API e instabilidade na integração já observada no cenário. | Média | Alto | Alta | Embora não haja confirmação de divergências atuais, a integração instável e a dependência externa tornam o risco relevante para a qualidade e a consistência do aplicativo. |
| R11 | Falhas na entrega das notificações | Usuários podem não receber avisos relevantes sobre consultas, lembretes ou alterações. | Funcionalidade de notificação prevista e dependência de seu mecanismo de envio, cuja confiabilidade não foi descrita no contexto. | Média | Médio | Média | Trata-se de uma inferência baseada em uma funcionalidade existente no projeto. A probabilidade e o impacto são plausíveis, mas não há evidência de falha atual nem indicação de consequência crítica. |
| R12 | Risco de exposição inadequada de dados médicos | Tratamento incorreto de dados sensíveis, perda de confiabilidade e possíveis problemas relacionados ao uso de informações de usuários e prontuários. | Natureza sensível dos dados médicos e troca de informações com sistema externo. | Média | Alto | Alta | É uma inferência baseada no domínio do projeto, não há evidência de incidente ou de controle inadequado. A sensibilidade dos dados eleva o impacto a alto, mesmo com probabilidade não confirmada. |

## Síntese qualitativa

### Principais conclusões da análise

- Os riscos diretamente relacionados à integração externa são os mais críticos, pois a integração já apresenta instabilidade, passou por mudanças recentes e é uma condição indispensável para a entrega.
- Os riscos R04 e R05 possuem evidências explícitas no cenário e aumentam a possibilidade de atrasos e retrabalho no fluxo de desenvolvimento.
- Os demais riscos são inferências associadas às funcionalidades previstas ou à composição da equipe e não devem ser interpretados como problemas já confirmados.

### Relações e dependências relevantes

- R01, R02 e R03 formam uma cadeia direta de dependência: instabilidade e mudanças externas podem afetar a integração indispensável e comprometer a entrega.
- R04 e R08 estão relacionados às alterações de requisitos no fluxo de agendamento, podendo gerar retrabalho e regressões em módulos já desenvolvidos ou em progresso.
- R05 pode ampliar os efeitos de R04, R06, R07 e R08, pois a sobrecarga reduz a capacidade da equipe de avançar e validar simultaneamente várias mudanças.
- R06 depende do estado real das funcionalidades concluídas, ainda não detalhado no contexto.
- R07 pode intensificar o impacto de R04, R08, R09 e R10 caso o volume de alterações ultrapasse a capacidade de validação de um único tester.
- R10 está associado à integração externa e pode ser agravado pelas condições descritas em R01 e R02.

### Riscos considerados mais relevantes

Os riscos classificados como críticos são:

- R01 — Instabilidade da integração com o prontuário médico;
- R02 — Mudanças incompatíveis no sistema externo;
- R03 — Dependência crítica do sistema externo;
- R05 — Sobrecarga da equipe de desenvolvimento.

Esses riscos apresentam condições explícitas no cenário ou podem comprometer gravemente uma dependência indispensável à entrega. Riscos com criticidade alta, especialmente R04, R06, R07, R08, R10 e R12, exigem acompanhamento relevante por serem capazes de comprometer prazos, qualidade ou objetivos importantes do projeto.
