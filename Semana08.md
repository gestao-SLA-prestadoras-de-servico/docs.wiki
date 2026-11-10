# Semana 08 — 25 a 31/10/2026

**Projeto:** FlowSLA / Nivelo  
**Período:** 25 a 31/10/2026

## Resumo da semana
Foram implementadas as bases de autenticação/autorização com Keycloak e continuou a evolução de componentes, acessibilidade, animações e organização da landing page.

## Atividades por dia e responsável

| Dia | Responsável | Resumo das atividades | Evidências |
|---|---|---|---|
| **27/10** | **Rangel (@rangelro)** | Preparou importação do realm Keycloak e usuário gestor inicial; implementou validação de JWT e restrição de endpoints conforme papéis. | [PR #103](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/103), [commit](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/5fa34a0e84330bd6b747c0ccface5b3746d6db65) |
| **29/10** | **Rangel** | Adicionou cliente da Admin API do Keycloak com timeout, retries e tratamento de contas órfãs. As tasks de plataforma #30–#34 foram fechadas nesse dia. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/17baa8aa0cfd8ea914cd29693d300f3ec55f25c3), [issue #34](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/34) |
| **29/10** | **Luis Felipe (@LuisF3L1P3dev)** | Criou diretivas reutilizáveis de botões e padronizou links, cards e títulos; corrigiu foco/fechamento de diálogos e refinou estados da landing. | [Commits](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/2/commits), [acessibilidade](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/c66f843de0abaa63e32e40a1bcb67912db39ffb8) |
| **30/10** | **Luis Felipe** | Implementou narrativa visual do fluxo de atendimento e movimentos ligados à rolagem; validou teclado e limpou estilos residuais. | [Narrativa](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/02a968ec7760abb780f0ab7c283efaf18b3ec595), [animações](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/cab4f68c14ffd323221f4171dc5ed6627827e9cc) |
| **31/10** | **Luis Felipe** | Realizou rodada adicional de refatoração da landing page. | [Commit](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/234672e68c3be0221d0f7c7bb79b96fe86c20ad5) |

## Fechamento
O [PR #103](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/103) de autenticação permaneceu em desenvolvimento/revisão e só foi integrado em 04/11. A landing permaneceu em trabalho até o merge de 02/11. Não foram identificados registros individuais adicionais em 25, 26 e 28/10 nas fontes analisadas.

> Critério: datas de autoria em UTC−3, tarefas e PRs. Fechamento de issue é diferente de commit e de merge.