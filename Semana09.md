# Semana 09 — 01 a 07/11/2026

**Projeto:** FlowSLA / Nivelo  
**Período:** 01 a 07/11/2026

## Resumo da semana
A semana concentrou entregas de backend em auditoria, cadastro de clientes/usuários e OpenAPI, enquanto o frontend ganhou uma landing refinada, login demonstrativo e os portais iniciais de Cliente, Técnico e Gestor. Diversos PRs foram integrados à branch `develop`.

## Atividades por dia e responsável

| Dia | Responsável | Resumo das atividades | Evidências |
|---|---|---|---|
| **02/11** | **Gabriel Enzo (@genzo-dev)** | Concluiu testes/qualidade da landing, ajustou execução do Firefox no GitHub Actions e realizou merge do PR inicial da landing. | [PR #2](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/2), [commit do CI](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/45fa105355616d1f1441e04ac5e63e4604a2a748) |
| **02/11** | **Luis Felipe (@LuisF3L1P3dev)** | Refinou visual mobile da landing, rolagem e cards, completou migração de estilos para Tailwind e organizou diretivas reutilizáveis. | [PR #3](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/3), [commits](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/3/commits) |
| **03/11** | **Rangel (@rangelro)** | Desenvolveu trilha de auditoria imutável, cadastro de clientes, documentação OpenAPI/Swagger com PKCE e cadastro de usuários integrado ao Keycloak. | [PR auditoria #104](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/104), [cadastro #105](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/105), [usuários/OpenAPI #106](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/106) |
| **04/11** | **Luis Felipe** | Criou telas e rotas demonstrativas de acesso/login e shell compartilhado para Cliente, Técnico e Gestor. | [PR login #4](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/4), [PR perfis #5](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/5) |
| **04/11** | **Gabriel Enzo** | Atualizou URL do frontend no backend e integrou o PR de autenticação com Keycloak. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/933ee7310918ec604923825050f6fc45b3bd8274), [PR #103](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/103) |
| **05/11** | **Rangel** | Implementou consultas de usuários, técnicos, perfil corrente e gestores ativos, com tratamento de indisponibilidade do Keycloak. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/c04d3977f64fc7f1897905a64032103595f18ee1) |
| **05/11** | **Luis Felipe** | Corrigiu falhas de testes E2E/SSR/Firefox, construiu o portal demonstrativo do Cliente (FE-010 a FE-012) e as telas do Técnico (FE-013 a FE-017). | [PR cliente #6](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/6), [PR técnico #7](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/7) |
| **05/11** | **Gabriel Enzo** | Realizou merge da reformulação visual da landing. | [PR #3](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/3) |
| **06/11** | **Gabriel Enzo** | Integrou os PRs de login demonstrativo e das áreas dos três perfis no frontend; integrou auditoria no backend (merge registrado na madrugada de UTC). | [Frontend #4](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/4), [#5](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/5), [Backend #104](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/104) |
| **06/11** | **Luis Felipe** | Corrigiu badges/hidratação E2E; iniciou a implementação das telas demonstrativas do Gestor: clientes, contratos, políticas de SLA, usuários, fila e operações de chamados. | [PR #8](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/8), [commits](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/8/commits) |
| **07/11** | **Luis Felipe** | Aprimorou fila e painel operacional do Gestor; acrescentou relatórios de SLA e consulta demonstrativa de auditoria. | [PR #8](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/8) |

## Fechamento
- **Backend:** autenticação básica [#103](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/103) integrada em 04/11 e auditoria [#104](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/104) em 06/11. Cadastro e OpenAPI aguardavam os merges seguintes.
- **Frontend:** landing [#2](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/2) integrada em 02/11, reformulação [#3](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/3) em 05/11, login [#4](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/4) e shells [#5](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/5) em 06/11. Portais Cliente/Técnico ainda estavam em PRs, integrados em 08/11. O portal Gestor permaneceu em revisão.
- **01/11:** sem atividade individual adicional confirmada.

> O frontend destas entregas é **demonstrativo**: dados locais e fluxos simulados; não equivale a integração completa com autenticação e APIs do backend. Datas de commits em UTC−3; para merges vale a data do GitHub no PR.