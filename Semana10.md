# Semana 10 — 08 a 14/11/2026

**Projeto:** FlowSLA / Nivelo  
**Período:** 08 a 14/11/2026  
**Registro parcial atualizado em 10/11/2026.** Não há apuração futura de 11 a 14/11.

## Resumo da semana
Foram integrados os portais demonstrativos do Cliente e do Técnico e módulos de cadastro/autenticação no backend. Prosseguiram os PRs de inativação de usuários e outbox/RabbitMQ; no frontend, chegaram à revisão o portal Gestor, notificações, relatórios, auditoria e testes de acessibilidade. Também houve reorganização/abertura das tasks do frontend no Kanban.

## Atividades por dia e responsável

| Dia | Responsável | Resumo das atividades | Evidências e estado |
|---|---|---|---|
| **08/11** | **Gabriel Enzo (@genzo-dev)** | Realizou merge dos portais demonstrativos de Cliente e Técnico no frontend e do cadastro de clientes no backend. | [Frontend #6](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/6) e [#7](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/7); [Backend #105](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/105) — **integrados** |
| **08/11** | **Rangel (@rangelro)** | Implementou inativação de usuários, regras de substituto e compensação no Keycloak; depois revisou processamento assíncrono e cobertura de testes. | [PR #108](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/108), [PR #109](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/109) — **abertos/em revisão** |
| **09/11** | **Gabriel Enzo** | Realizou merge da documentação OpenAPI e cadastro de usuários, além das consultas de perfil/técnicos. | [Backend #106](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/106) e [#107](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/107) — **integrados** |
| **09/11** | **Rangel** | Implementou infraestrutura de outbox transacional, topologia versionada do RabbitMQ, publicador de eventos e esquemas compartilhados de notificações; organizou documentação e testes por módulo. | [PR backend #110](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/110) — **aberto/em revisão**, ainda não integrado |
| **09/11** | **Luis Felipe (@LuisF3L1P3dev)** | Apresentou PRs do portal do Gestor (FE-018 a FE-027), notificações (FE-028), indicadores e relatórios de SLA (FE-029 a FE-033), incluindo exportação **simulada**, filtros e metadados de evidências. | [PR #8](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/8), [#9](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/9), [#10](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/10) — **abertos/em revisão** |
| **09/11** | **Luis Felipe** | Abriu a revisão de acessibilidade, responsividade e testes E2E das jornadas demonstrativas Cliente/Técnico/Gestor (FE-034/035). | [PR #11](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/11) — **aberto/em revisão** |
| **10/11** | **Luis Felipe** | Criou e atribuiu ao próprio perfil as issues **FRONTEND-02 a FRONTEND-35** no repositório de backend e as organizou no Kanban; tarefas recém-criadas representam planejamento/acompanhamento, não conclusão. | [Ex.: FE-02](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/111), [FE-35](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/144), [Kanban](https://github.com/orgs/gestao-SLA-prestadoras-de-servico/projects/2/views/1) |

## Fechamento parcial (10/11)
- **Integrado à `develop`:** frontend #6–#7; backend #105–#107.
- **Em revisão, ainda não integrado:** frontend #8–#11; backend #108–#110.
- **Funcionalidades demonstrativas:** os fluxos de Cliente/Técnico/Gestor usam dados locais/simulados. A exportação apresentada em FE-031 não gera arquivo real e os PRs mais recentes não adicionam integração completa à API.
- **Kanban:** tickets `FRONTEND-02` a `FRONTEND-35` criados em 10/11; não confundir seu estado aberto com ausência de protótipos já existentes nas branches.
- **11–14/11:** datas futuras em relação ao levantamento; sem registro de entregas.

> Datas dos commits em UTC−3. As datas de PR/merge são as informadas pelo GitHub; possíveis diferenças de dia ao redor da meia-noite decorrem do fuso. A indicação *em revisão* é fotografia do estado consultado em 10/11, não garantia de revisão formal concluída.