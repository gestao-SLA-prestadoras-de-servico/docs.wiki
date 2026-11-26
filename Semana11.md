# Semana 11 (15/11/2026 a 21/11/2026)

## Resumo da semana

A semana foi marcada pela consolidação das funcionalidades principais do NIVELO (FlowSLA), com a integração dos módulos de chamados, SLA, evidências e retenção ao backend, a incorporação do microsserviço de notificações e a conexão do frontend Angular às APIs reais. Foram também realizados testes de integração, mensageria, autenticação e fluxos de atendimento.

## Atividades por integrante e dia

### Luis Felipe — `LuisF3L1P3dev`

| Data | Atividades |
| --- | --- |
| 17/11 | Integração à `develop` dos PRs do microsserviço de notificações, reunindo as entregas MS-NOT-01 a MS-NOT-18: estrutura, mensageria, persistência, e-mail, resiliência, autenticação, API, retenção, observabilidade, testes, CI e documentação operacional. |
| 18/11 | Implementação das cinco tarefas de retenção do backend: rotina diária e limpeza da outbox, expurgo de evidências vencidas e auditoria, limpeza de objetos órfãos no MinIO e consulta de metadados de evidências expurgadas. Atualização da documentação e dos testes. |
| 19/11 | Correção do teste HTTP HEAD relativo ao download de evidências (evidência-04), durante a preparação da branch de retenção. |
| 20/11 | Integração do PR de retenção à `develop`, com as entregas e validações descritas no PR #152 (merge realizado por Gabriel Enzo). |

Referências: [MS #1](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/pull/1), [MS #2](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/pull/2), [backend #152](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/152), [correção do teste HEAD](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/d4b895a0).

### Rangel — `rangelro`

| Data | Atividades |
| --- | --- |
| 16/11 | Implementação das operações de posicionamento, atribuição e reatribuição de técnico, preferências de notificação, cancelamento e início do atendimento. Implementação do armazenamento e processamento de evidências no MinIO. Integração à develop dos módulos de outbox e cadastro de contratos/políticas. |
| 17/11 | Implementação de conclusão, validação e reabertura do chamado, transferência de chamados na inativação de técnico, rotinas de violação de SLA e validação automática. Alinhamento dos contratos do microsserviço com o backend, inclusão de filas de retry e documentação da integração. Integração do módulo SLA à develop. |
| 18/11 | Integração do frontend às APIs reais e ao Keycloak. Ajuste do Docker Compose de desenvolvimento para incluir o microsserviço, sem exigir o checkout externo no CI do backend. Correções de bind mounts para SELinux. Execução documentada do fluxo real de atendimento pelo navegador. |

Referências: [backend #110](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/110), [#145](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/145), [#146](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/146), [#147](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/147), [#148](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/148), [#149](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/149), [#150](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/150), [#151](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/151), [frontend #12](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/12), [MS #3](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/pull/3).

### Gabriel Enzo — `genzo-dev`

| Data | Atividades |
| --- | --- |
| 16/11 | Integração dos PRs de outbox e cadastro à `develop` do backend (#110 e #145). |
| 17/11 | Integração do módulo de SLA à `develop` (#146). |
| 18/11 | Integração das funcionalidades de chamados (01–15) e evidências ao backend (#147, #148, #149 e #150). |
| 19/11 | Integração dos PRs de comunicação frontend/backend/microsserviço (backend #151 e frontend #12). Sincronização da branch de retenção com a `develop`. |
| 20/11 | Merge do PR #152, consolidando as cinco tarefas de retenção no backend. |

Nos dias 15 e 21/11 não foram encontrados commits ou merges no histórico consultado das três branches `develop`. Isso não implica ausência de trabalho fora delas.

## Tarefas e entregas integradas

| Módulo | Tarefas / issues | Entrega |
| --- | --- | --- |
| Outbox | [#38–#41](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/38), outbox-05 | Registro transacional, publicação de eventos, topologia RabbitMQ, contratos e isolamento de falhas por destino. |
| Cadastro | [#43–#45](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/43) | Contratos, políticas de SLA versionadas e vínculo entre contrato e política. |
| SLA | [#46–#50](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/46) | Calendário da janela comercial, três relógios, recálculo de prazos, reabertura e apuração final. |
| Chamados | [#51–#65](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/51) | Ciclo de vida, abertura, consulta por perfil, prioridade, atribuição, atendimento, cancelamento, conclusão, validação, reabertura e rotinas automáticas. |
| Evidências | [#66–#70](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/66) | Upload, validação, sanitização, armazenamento, processamento assíncrono, download e reprocessamento. |
| Retenção | [#74–#78](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/74) | Limpeza da outbox publicada após 7 dias; evidências de chamados encerrados/cancelados após 180 dias; auditoria após 5 anos; objetos órfãos após 24h; consulta de metadados expurgados pelo gestor. |
| Notificações | [#85–#102](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/85) | Consolidação de MS-NOT-01 a MS-NOT-18 e compatibilização com os contratos e a topologia do backend. |
| Frontend | [PR #12](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/12) | Login real via Keycloak/OIDC, integração das jornadas de cliente, técnico e gestor, chamadas às APIs e sino de notificações reais. As telas sem endpoints disponíveis permanecem demonstrativas. |

**Nota de acompanhamento:** a tabela indica entregas comprovadas por merges e commits, não transições do Kanban. Na consulta às issues, os grupos de outbox, cadastro, SLA, chamados, evidências, retenção e MS-NOT ainda constavam abertos. As issues de frontend #127–#144 também constavam abertas. O status histórico das colunas do GitHub Projects não pôde ser consultado; não foi atribuído status Done sem confirmação.

## Testes e validações

- **17/11 — Backend e microsserviço:** o [relatório de integração](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/blob/develop/docs/testes/integracao-backend.md) registra 526 testes no backend, 175 testes unitários e 84 de integração no MS, sem falhas nessas execuções. Foram exercitados contratos JSON, publicação pela outbox, consumo RabbitMQ, idempotência, retries, DLQ e recuperação SMTP.
- **18/11 — Frontend:** o [PR #12](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/12) registra 63 testes em 20 arquivos aprovados, além de lint, verificação TypeScript e build. Foi executado manualmente o fluxo integrado de cadastro, abertura, atribuição, atendimento, envio de evidência, conclusão e validação pelo cliente, com notificação real. Os testes E2E antigos do Playwright não foram validados e precisam de adequação ao login real.
- **Retenção:** o [PR #152](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/152) registra 495 testes aprovados, uso de Testcontainers, validação da comunicação backend → RabbitMQ → MS e consulta autenticada dos metadados de evidências expurgadas pelo navegador. A rotina automática ficou desativada no ambiente integrado durante a validação para preservar os dados.
- Os relatórios de resiliência e escalabilidade do MS foram incorporados nesta semana pelo PR #2, mas as execuções originais documentadas são de 12/11. O relatório de 17/11 informa que os perfis de resiliência e escala adaptados ao contrato novo ainda não foram reexecutados.

Os números representam execuções distintas reportadas nos PRs e documentos; não devem ser somados como contagem de testes únicos ou interpretados como uma nova execução realizada para este relatório.

## Pendências e próximos passos

- Atualizar os testes Playwright para autenticação real e APIs integradas, com uma suíte E2E automatizada dos três projetos.
- Alinhar a validação de e-mail no cadastro e nos contratos de notificação (o relatório de 17/11 registra rejeição de determinados domínios na DLQ).
- Reexecutar resiliência e escalabilidade após as alterações de contrato e conferir os workflows do CI.
- Implementar/integrar os endpoints ainda ausentes para relatórios, exportação, auditoria e demais telas demonstrativas, conforme os requisitos; conferir a evolução específica da consulta de evidência expurgada após o PR de retenção.
- Preparar a configuração de produção do frontend e o ambiente de homologação/deploy, sem presumir publicação já realizada no período.
- Revisar os estados das tarefas no GitHub Projects e conciliar as issues abertas com as entregas integradas.

## Fontes e critério de levantamento

- [Histórico backend/develop](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commits/develop/)
- [Histórico ms-notifications/develop](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/commits/develop/)
- [Histórico frontend/develop](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commits/develop/)
- [Issues do backend](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues)
- [Kanban do projeto](https://github.com/orgs/gestao-SLA-prestadoras-de-servico/projects/2/views/1) (acesso não disponível nesta consulta)

Período de 15/11/2026 a 21/11/2026, inclusive, no fuso America/Fortaleza (UTC−3). O levantamento identificou 27 commits no backend, 5 no MS e 2 no frontend no intervalo, incluindo commits de merge. Foram identificados 9 PRs mesclados no backend, 3 no MS e 1 no frontend. As contribuições anteriores incorporadas por merge na semana foram tratadas como entregas integradas, não como código necessariamente escrito na semana. A atribuição das atividades segue autoria dos commits e PRs e autoria dos merges, sem inferir horas trabalhadas ou revisões não comprovadas.