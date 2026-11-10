# Semana 07 — 18 a 24/10/2026

**Projeto:** FlowSLA / Nivelo  
**Período:** 18 a 24/10/2026

## Resumo da semana
A equipe evoluiu a infraestrutura do backend, a organização do Angular e a landing page. Foram introduzidos ajustes de Docker Compose, RabbitMQ, testes E2E e Tailwind CSS, além do planejamento das tarefas do microsserviço de notificações.

## Atividades por dia e responsável

| Dia | Responsável | Resumo das atividades | Evidências |
|---|---|---|---|
| **19/10** | **Gabriel Enzo (@genzo-dev)** | Documentou o plano de refatoração do frontend. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/b142ec132c36a559c3a278adf0342ec15703670d) |
| **20/10** | **Rangel (@rangelro)** | Completou as dependências do app-principal no Docker Compose e reforçou a imagem de produção. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/6efc2bd5c463d99efc766882e0590a8eb7ae16ab) |
| **21/10** | **Gabriel Enzo** | Corrigiu configuração do servidor SSR, hosts permitidos e sincronização da branch da landing. | [Commits](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/2/commits) |
| **22/10** | **Rangel** | Padronizou schema e persistência, relógio injetável e respostas de erro da API. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/f5ff38c84632d096f9d614a5f326b01d27155ac2) |
| **22/10** | **Gabriel Enzo** | Documentou a estrutura de diretórios do frontend. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/f8a9768f190a4475ae99e52794f388fbd0c53aa8) |
| **22/10** | **Luis Felipe (@LuisF3L1P3dev)** | Estruturou o backlog do microsserviço de notificações, criando as tarefas MS-NOT-01 a MS-NOT-18; **planejamento, não implementação**. | [Primeira task](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/85), [Última task](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/102) |
| **23/10** | **Gabriel Enzo** | Reorganizou componentes da landing, adicionou aliases e testes de diálogos, configurou Playwright no CI e ajustou definições de RabbitMQ/Docker no backend. Realizou merges de infraestrutura. | [Frontend](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/2/commits), [Backend #83](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/83), [#84](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/84) |
| **23/10** | **Luis Felipe** | Migrou estilos da landing para Tailwind CSS 4. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/7929822c2c7661ee29168bf61eb80f517e13f7ff) |

## Fechamento
Os PRs do backend [#83](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/83) e [#84](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/84) foram integrados em 23/10. A evolução da landing permaneceu no [PR #2](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/2), integrado apenas em 02/11. Sem atividades individuais adicionais confirmadas em 18 e 24/10 nos históricos analisados.

> Fonte: commits/PRs dos repositórios `backend` e `frontend` e issues do quadro. Datas dos commits em UTC−3. Alterações feitas antes do período mas integradas nele são tratadas como merge, não como implementação naquele dia.