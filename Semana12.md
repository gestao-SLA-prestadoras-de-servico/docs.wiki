<html>
<body>
<!--StartFragment--><h1><span>Semana 12 (22/11/2026 a 28/11/2026)</span></h1><h2><span>Resumo da semana</span></h2><p><span>Durante a décima segunda semana de desenvolvimento do FlowSLA, as atividades foram concentradas na implementação da exportação de relatórios gerenciais de cumprimento de SLA, na segurança dos endpoints de métricas e na integração da infraestrutura de observabilidade.</span></p><p><span>Foram realizadas melhorias nos testes de integração com o Keycloak, na configuração dos ambientes Docker Compose e na coleta de métricas do backend e das filas do RabbitMQ utilizando Prometheus e Grafana.</span></p><h2><span>Atividades realizadas por integrante</span></h2><h3><span>Gabriel Enzo</span></h3><h4><span>22/11/2026 — Domingo</span></h4><ul><li><p><span>Implementação da exportação dos relatórios gerenciais de cumprimento de SLA nos formatos PDF e CSV.</span></p></li><li><p><span>Inclusão da razão social dos clientes e dos nomes dos técnicos nos relatórios.</span></p></li><li><p><span>Implementação de filtros por período, cliente e técnico.</span></p></li><li><p><span>Integração da biblioteca OpenPDF para geração de documentos.</span></p></li><li><p><span>Atualização dos contratos OpenAPI e da documentação dos relatórios.</span></p></li><li><p><span>Aumento do tempo limite de inicialização dos contêineres Keycloak nos testes de integração.</span></p></li><li><p><span>Registro dos resultados dos testes automatizados da exportação dos relatórios.</span></p></li></ul><h4><span>23/11/2026 — Segunda-feira</span></h4><ul><li><p><span>Desenvolvimento e validação da autenticação da coleta de métricas do backend, conforme relatório de testes registrado nessa data.</span></p></li><li><p><span>Configuração de uma conta de serviço exclusiva para o monitoramento.</span></p></li><li><p><span>Validação de tokens JWT, permissões, audiência e expiração.</span></p></li><li><p><span>Verificação do acesso autorizado ao endpoint de métricas.</span></p></li><li><p><span>Identificação de falhas nos testes relacionados aos cabeçalhos de segurança e à exportação de relatórios PDF.</span></p></li></ul><h4><span>24/11/2026 — Terça-feira</span></h4><ul><li><p><span>Não foram identificados commits na branch </span><code><span>develop</span></code><span> nesta data.</span></p></li></ul><h4><span>25/11/2026 — Quarta-feira</span></h4><ul><li><p><span>Não foram identificados commits na branch </span><code><span>develop</span></code><span> nesta data.</span></p></li></ul><h4><span>26/11/2026 — Quinta-feira</span></h4><ul><li><p><span>Não foram identificados commits na branch </span><code><span>develop</span></code><span> nesta data.</span></p></li></ul><h4><span>27/11/2026 — Sexta-feira</span></h4><ul><li><p><span>Implementação da task </span><code><span>[observabilidade - 01]</span></code><span>.</span></p></li><li><p><span>Criação do client </span><code><span>flowsla-metrics</span></code><span> no Keycloak.</span></p></li><li><p><span>Configuração da permissão exclusiva </span><code><span>metrics.read</span></code><span>.</span></p></li><li><p><span>Implementação da proteção do endpoint </span><code><span>/actuator/prometheus</span></code><span>.</span></p></li><li><p><span>Configuração da autenticação OAuth 2.0 utilizando Client Credentials.</span></p></li><li><p><span>Implementação de testes automatizados de segurança das métricas.</span></p></li><li><p><span>Atualização das variáveis de ambiente e configurações do Keycloak.</span></p></li><li><p><span>Documentação dos procedimentos de autenticação e autorização da coleta de métricas.</span></p></li><li><p><span>Realização de testes manuais da integração entre Prometheus e Grafana em ambiente isolado.</span></p></li></ul><h4><span>28/11/2026 — Sábado</span></h4><ul><li><p><span>Implementação da task </span><code><span>[observabilidade - 02]</span></code><span>, integrando Prometheus e Grafana ao Docker Compose.</span></p></li><li><p><span>Configuração de volumes persistentes para armazenamento das métricas e configurações do Grafana.</span></p></li><li><p><span>Configuração do datasource do Prometheus no Grafana.</span></p></li><li><p><span>Implementação de health checks e ajustes no tempo de inicialização do Grafana.</span></p></li><li><p><span>Implementação da task </span><code><span>[observabilidade - 03]</span></code><span>, responsável pela coleta autenticada das métricas do backend.</span></p></li><li><p><span>Validação da renovação automática dos tokens utilizados pelo Prometheus.</span></p></li><li><p><span>Monitoramento dos eventos pendentes na Outbox e das violações de SLA.</span></p></li><li><p><span>Implementação da task </span><code><span>[observabilidade - 04]</span></code><span>, responsável pela coleta das métricas do RabbitMQ.</span></p></li><li><p><span>Monitoramento da quantidade de mensagens nas filas, consumidores, mensagens sem confirmação e Dead Letter Queues (DLQ).</span></p></li><li><p><span>Validação dos mecanismos de confirmação ACK e rejeição NACK.</span></p></li><li><p><span>Atualização do README, documentação técnica e roteiros de testes manuais.</span></p></li></ul><h3><span>Luis Felipe</span></h3><p><span>Não foram identificados novos commits de autoria de Luis Felipe nas branches </span><code><span>develop</span></code><span> dos repositórios analisados durante o período da Semana 12.</span></p><h3><span>Rangel</span></h3><p><span>Não foram identificados novos commits de autoria de Rangel nas branches </span><code><span>develop</span></code><span> dos repositórios analisados durante o período da Semana 12.</span></p><blockquote><p><span>A ausência de commits na branch </span><code><span>develop</span></code><span> não significa ausência de atividades em branches individuais, planejamento, reuniões ou outras atividades do projeto.</span></p></blockquote><div><hr></div><h2><span>Tarefas desenvolvidas na semana</span></h2>
## Tarefas desenvolvidas na semana

| Tarefa | Descrição | Responsável identificado | Evidência |
| --- | --- | --- | --- |
| `[relatório - 02]` | Exportar o relatório em PDF e CSV | Gabriel Enzo | Código integrado |
| `[observabilidade - 01]` | Autenticar e autorizar a coleta de métricas do backend | Gabriel Enzo | Código integrado |
| `[observabilidade - 02]` | Integrar Prometheus e Grafana ao Docker Compose | Gabriel Enzo | Código integrado |
| `[observabilidade - 03]` | Coletar e conferir métricas do backend | Gabriel Enzo | Código integrado |
| `[observabilidade - 04]` | Coletar métricas do RabbitMQ | Gabriel Enzo | Código integrado |

<div><hr></div><h2><span>Próximos passos</span></h2><ul><li><p><span>Consolidar os dashboards gerenciais e operacionais no Grafana.</span></p></li><li><p><span>Integrar as métricas do microsserviço à infraestrutura central de observabilidade.</span></p></li><li><p><span>Validar a infraestrutura de monitoramento nos ambientes de teste e produção.</span></p></li><li><p><span>Executar novamente a suíte completa de testes do backend.</span></p></li><li><p><span>Validar a apresentação e abertura dos relatórios exportados.</span></p></li><li><p><span>Realizar testes integrados entre frontend, backend e microsserviço.</span></p></li><li><p><span>Preparar as evidências de funcionamento, desempenho e resiliência exigidas pela banca DSC.</span></p></li></ul><h2><span>Referências</span></h2><h3><span>Repositórios</span></h3><ul><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/tree/develop"><span>Backend — develop</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/frontend/tree/develop"><span>Frontend — develop</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/tree/develop"><span>MS Notifications — develop</span></a></p></li><li><p><a href="https://github.com/orgs/gestao-SLA-prestadoras-de-servico/projects/2/views/1"><span>Kanban do projeto</span></a></p></li></ul><h3><span>Commits relevantes</span></h3><ul><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/019dd1549f3556a505ebaefdaa5b096f07a20b8e"><span>Ajustar tempo de inicialização do Keycloak</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/44a02a993e7982977f09c975c2440e31e233067b"><span>Exportar relatórios de SLA</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/7c806616f58f094c7b8750803fc8a03287c06809"><span>Observabilidade 01 — Autenticação de métricas</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/d68b4fba0150a34b8e1c7807f3f4da15c3215c9f"><span>Proteção do endpoint Prometheus</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/37d381cf06fab33990802ee7100d3b40bb448667"><span>Observabilidade 02 — Prometheus e Grafana</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/e8a4269085bc97e07fc412220df033b6d0ab0dd6"><span>Observabilidade 03 — Métricas do backend</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/cb597c67986809c3e50989be5fca1c304b28ab73"><span>Observabilidade 04 — Métricas do RabbitMQ</span></a></p></li></ul><h3><span>Documentação dos testes</span></h3><ul><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/relatorio/relatorio-02-exportar-cumprimento-sla.md"><span>Exportação de relatórios PDF e CSV</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-01-autenticar-scrape-backend.md"><span>Observabilidade 01</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-02-integrar-prometheus-grafana-compose.md"><span>Observabilidade 02</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-03-coletar-conferir-metricas-backend.md"><span>Observabilidade 03</span></a></p></li><li><p><a href="https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-04-coletar-metricas-rabbitmq.md"><span>Observabilidade 04</span></a></p></li></ul><div><hr></div><h2><span>Considerações finais</span></h2><p><span>A Semana 12 representou um avanço importante na preparação do FlowSLA para a entrega do Projeto Integrador de Desenvolvimento de Sistemas Corporativos, especialmente nos requisitos de geração de relatórios, observabilidade, segurança e monitoramento da mensageria.</span></p><p><span>As implementações realizadas fornecem a base necessária para demonstrar o comportamento da aplicação sob uso, acompanhar indicadores operacionais e identificar falhas na arquitetura distribuída.</span></p><!--EndFragment-->
</body>
</html># Semana 12 (22/11/2026 a 28/11/2026)

## Resumo da semana

Durante a décima segunda semana de desenvolvimento do FlowSLA, as atividades foram concentradas na implementação da exportação de relatórios gerenciais de cumprimento de SLA, na segurança dos endpoints de métricas e na integração da infraestrutura de observabilidade.

Foram realizadas melhorias nos testes de integração com o Keycloak, na configuração dos ambientes Docker Compose e na coleta de métricas do backend e das filas do RabbitMQ utilizando Prometheus e Grafana.

## Atividades realizadas por integrante

### Gabriel Enzo

#### 22/11/2026 — Domingo

- Implementação da exportação dos relatórios gerenciais de cumprimento de SLA nos formatos PDF e CSV.
- Inclusão da razão social dos clientes e dos nomes dos técnicos nos relatórios.
- Implementação de filtros por período, cliente e técnico.
- Integração da biblioteca OpenPDF para geração de documentos.
- Atualização dos contratos OpenAPI e da documentação dos relatórios.
- Aumento do tempo limite de inicialização dos contêineres Keycloak nos testes de integração.
- Registro dos resultados dos testes automatizados da exportação dos relatórios.

#### 23/11/2026 — Segunda-feira

- Desenvolvimento e validação da autenticação da coleta de métricas do backend, conforme relatório de testes registrado nessa data.
- Configuração de uma conta de serviço exclusiva para o monitoramento.
- Validação de tokens JWT, permissões, audiência e expiração.
- Verificação do acesso autorizado ao endpoint de métricas.
- Identificação de falhas nos testes relacionados aos cabeçalhos de segurança e à exportação de relatórios PDF.

#### 24/11/2026 — Terça-feira

- Não foram identificados commits na branch `develop` nesta data.

#### 25/11/2026 — Quarta-feira

- Não foram identificados commits na branch `develop` nesta data.

#### 26/11/2026 — Quinta-feira

- Não foram identificados commits na branch `develop` nesta data.

#### 27/11/2026 — Sexta-feira

- Implementação da task `[observabilidade - 01]`.
- Criação do client `flowsla-metrics` no Keycloak.
- Configuração da permissão exclusiva `metrics.read`.
- Implementação da proteção do endpoint `/actuator/prometheus`.
- Configuração da autenticação OAuth 2.0 utilizando Client Credentials.
- Implementação de testes automatizados de segurança das métricas.
- Atualização das variáveis de ambiente e configurações do Keycloak.
- Documentação dos procedimentos de autenticação e autorização da coleta de métricas.
- Realização de testes manuais da integração entre Prometheus e Grafana em ambiente isolado.

#### 28/11/2026 — Sábado

- Implementação da task `[observabilidade - 02]`, integrando Prometheus e Grafana ao Docker Compose.
- Configuração de volumes persistentes para armazenamento das métricas e configurações do Grafana.
- Configuração do datasource do Prometheus no Grafana.
- Implementação de health checks e ajustes no tempo de inicialização do Grafana.
- Implementação da task `[observabilidade - 03]`, responsável pela coleta autenticada das métricas do backend.
- Validação da renovação automática dos tokens utilizados pelo Prometheus.
- Monitoramento dos eventos pendentes na Outbox e das violações de SLA.
- Implementação da task `[observabilidade - 04]`, responsável pela coleta das métricas do RabbitMQ.
- Monitoramento da quantidade de mensagens nas filas, consumidores, mensagens sem confirmação e Dead Letter Queues (DLQ).
- Validação dos mecanismos de confirmação ACK e rejeição NACK.
- Atualização do README, documentação técnica e roteiros de testes manuais.

### Luis Felipe

Não foram identificados novos commits de autoria de Luis Felipe nas branches `develop` dos repositórios analisados durante o período da Semana 12.

### Rangel

Não foram identificados novos commits de autoria de Rangel nas branches `develop` dos repositórios analisados durante o período da Semana 12.

> A ausência de commits na branch `develop` não significa ausência de atividades em branches individuais, planejamento, reuniões ou outras atividades do projeto.

---

## Tarefas desenvolvidas na semana

| Tarefa | Descrição | Responsável identificado | Evidência |
|---|---|---|---|
| `[relatório - 02]` | Exportar o relatório em PDF e CSV | Gabriel Enzo | Código integrado |
| `[observabilidade - 01]` | Autenticar e autorizar a coleta de métricas do backend | Gabriel Enzo | Código integrado |
| `[observabilidade - 02]` | Integrar Prometheus e Grafana ao Docker Compose | Gabriel Enzo | Código integrado |
| `[observabilidade - 03]` | Coletar e conferir métricas do backend | Gabriel Enzo | Código integrado |
| `[observabilidade - 04]` | Coletar métricas do RabbitMQ | Gabriel Enzo | Código integrado |

As implementações de observabilidade também contribuem para os requisitos da issue [[#79 — Expor health checks e métricas](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/79)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/issues/79).

Os registros acima representam implementações identificadas no código-fonte, não necessariamente tarefas encerradas no Kanban.

---

## Avanços por repositório

### Backend

- Exportação de relatórios gerenciais em PDF e CSV.
- Melhorias na apresentação e identificação dos clientes e técnicos nos relatórios.
- Proteção dos endpoints de observabilidade.
- Integração do Prometheus e Grafana ao Docker Compose.
- Coleta autenticada das métricas do Spring Boot Actuator.
- Monitoramento das violações de SLA e dos eventos da Outbox.
- Monitoramento das filas do RabbitMQ.
- Melhorias nos testes de integração.
- Atualização da documentação técnica.

### Frontend

Não foram identificados novos commits na branch `develop` durante o período analisado.

As implementações de exportação de relatórios realizadas no backend fornecem os recursos necessários para a integração e utilização dessas funcionalidades pela interface web.

### Microsserviço de notificações

Não foram identificados novos commits na branch `develop` durante o período analisado.

A implementação da coleta de métricas do RabbitMQ no backend contribui para a observabilidade da arquitetura de mensageria utilizada pelo microsserviço, permitindo acompanhar mensagens pendentes, consumidores, confirmações e DLQs.

---

## Testes e validações

| Teste | Resultado registrado |
|---|---|
| Suíte completa do backend — 22/11 | 539 testes aprovados, sem falhas ou erros |
| Testes específicos de relatórios | 18 testes aprovados, antes da revisão dos nomes nas exportações |
| Segurança do endpoint Prometheus | 17 cenários aprovados |
| Autorização e perfil de negócio | 13 testes aprovados |
| Autenticação real via Keycloak | Validada |
| Inicialização do Prometheus e Grafana | Validada após ajustes nos health checks |
| Persistência das métricas após recriação dos contêineres | Validada |
| Renovação automática dos tokens OAuth 2.0 | Validada |
| Monitoramento das violações de SLA | Validado |
| Monitoramento dos eventos pendentes da Outbox | Validado |
| Coleta das métricas do RabbitMQ | Validada |
| Confirmação ACK, rejeição NACK e encaminhamento para DLQ | Validados |

Durante os testes de observabilidade, uma execução completa do backend registrou 556 testes, com duas falhas. Foram realizados ajustes, mas a execução completa seguinte foi interrompida após 101 testes concluídos sem falhas.

As verificações manuais da infraestrutura de observabilidade foram realizadas em ambientes de desenvolvimento isolados. A validação completa dos ambientes de teste e produção permaneceu pendente nos relatórios correspondentes.

---

## Dificuldades encontradas

- Tempo elevado de inicialização do Keycloak durante os testes de integração.
- Falhas iniciais nos health checks do Grafana durante suas migrações internas.
- Problemas de permissão em arquivos internos do RabbitMQ no ambiente descartável de testes.
- Necessidade de proteger o endpoint de métricas sem conceder permissões administrativas ou de negócio ao Prometheus.
- Falhas identificadas em testes de segurança e exportação de relatórios.
- Necessidade de validar as configurações de observabilidade nos demais ambientes.

## Soluções adotadas

- Ajuste dos tempos de inicialização e configuração de logs nos testes.
- Ampliação do período de inicialização dos health checks do Grafana.
- Correção das permissões no ambiente descartável do RabbitMQ.
- Criação de uma conta de serviço exclusiva no Keycloak para a coleta de métricas.
- Utilização de OAuth 2.0 Client Credentials e permissões específicas para monitoramento.
- Isolamento dos ambientes de testes utilizando redes e volumes Docker independentes.
- Documentação dos procedimentos de reprodução dos testes e validações.

---

## Métricas de desenvolvimento

| Repositório | Commits identificados na develop |
|---|---:|
| Backend | 10 |
| Frontend | 0 |
| Microsserviço de notificações | 0 |
| **Total** | **10** |

Não foram identificados pull requests mesclados na branch `develop` durante o intervalo analisado.

### Distribuição dos commits

| Integrante | Commits |
|---|---:|
| Gabriel Enzo | 10 |
| Luis Felipe | 0 |
| Rangel | 0 |
| **Total** | **10** |

---

## Próximos passos

- Consolidar os dashboards gerenciais e operacionais no Grafana.
- Integrar as métricas do microsserviço à infraestrutura central de observabilidade.
- Validar a infraestrutura de monitoramento nos ambientes de teste e produção.
- Executar novamente a suíte completa de testes do backend.
- Validar a apresentação e abertura dos relatórios exportados.
- Realizar testes integrados entre frontend, backend e microsserviço.
- Preparar as evidências de funcionamento, desempenho e resiliência exigidas pela banca DSC.

## Referências

### Repositórios

- [[Backend — develop](https://github.com/gestao-SLA-prestadoras-de-servico/backend/tree/develop)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/tree/develop)
- [[Frontend — develop](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/tree/develop)](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/tree/develop)
- [[MS Notifications — develop](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/tree/develop)](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/tree/develop)
- [[Kanban do projeto](https://github.com/orgs/gestao-SLA-prestadoras-de-servico/projects/2/views/1)](https://github.com/orgs/gestao-SLA-prestadoras-de-servico/projects/2/views/1)

### Commits relevantes

- [[Ajustar tempo de inicialização do Keycloak](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/019dd1549f3556a505ebaefdaa5b096f07a20b8e)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/019dd1549f3556a505ebaefdaa5b096f07a20b8e)
- [[Exportar relatórios de SLA](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/44a02a993e7982977f09c975c2440e31e233067b)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/44a02a993e7982977f09c975c2440e31e233067b)
- [[Observabilidade 01 — Autenticação de métricas](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/7c806616f58f094c7b8750803fc8a03287c06809)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/7c806616f58f094c7b8750803fc8a03287c06809)
- [[Proteção do endpoint Prometheus](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/d68b4fba0150a34b8e1c7807f3f4da15c3215c9f)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/d68b4fba0150a34b8e1c7807f3f4da15c3215c9f)
- [[Observabilidade 02 — Prometheus e Grafana](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/37d381cf06fab33990802ee7100d3b40bb448667)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/37d381cf06fab33990802ee7100d3b40bb448667)
- [[Observabilidade 03 — Métricas do backend](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/e8a4269085bc97e07fc412220df033b6d0ab0dd6)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/e8a4269085bc97e07fc412220df033b6d0ab0dd6)
- [[Observabilidade 04 — Métricas do RabbitMQ](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/cb597c67986809c3e50989be5fca1c304b28ab73)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/cb597c67986809c3e50989be5fca1c304b28ab73)

### Documentação dos testes

- [[Exportação de relatórios PDF e CSV](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/relatorio/relatorio-02-exportar-cumprimento-sla.md)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/relatorio/relatorio-02-exportar-cumprimento-sla.md)
- [[Observabilidade 01](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-01-autenticar-scrape-backend.md)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-01-autenticar-scrape-backend.md)
- [[Observabilidade 02](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-02-integrar-prometheus-grafana-compose.md)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-02-integrar-prometheus-grafana-compose.md)
- [[Observabilidade 03](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-03-coletar-conferir-metricas-backend.md)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-03-coletar-conferir-metricas-backend.md)
- [[Observabilidade 04](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-04-coletar-metricas-rabbitmq.md)](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/develop/docs/testes/observabilidade/observabilidade-04-coletar-metricas-rabbitmq.md)

---

## Considerações finais

A Semana 12 representou um avanço importante na preparação do FlowSLA para a entrega do Projeto Integrador de Desenvolvimento de Sistemas Corporativos, especialmente nos requisitos de geração de relatórios, observabilidade, segurança e monitoramento da mensageria.

As implementações realizadas fornecem a base necessária para demonstrar o comportamento da aplicação sob uso, acompanhar indicadores operacionais e identificar falhas na arquitetura distribuída.