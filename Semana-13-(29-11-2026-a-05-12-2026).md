# Semana 13 (29/11/2026 a 05/12/2026)

## Resumo da semana

Durante a décima terceira semana de desenvolvimento do FlowSLA, as atividades foram concentradas na consolidação das funcionalidades gerenciais, integração dos relatórios com o frontend, centralização da observabilidade, preparação da implantação, reformulação da interface de acesso e melhoria da qualidade do software.

Foram implementados testes ponta a ponta utilizando a infraestrutura real do sistema, melhorias nas pipelines de integração contínua e otimizações na execução dos testes automatizados.

Também foram cadastradas novas tarefas relacionadas à qualidade, implantação e apresentação final do Projeto Integrador de Desenvolvimento de Sistemas Corporativos (DSC).

---

## Atividades realizadas por integrante

### Gabriel Enzo

#### 30/11/2026 — Segunda-feira

- Implementação da coleta de métricas do microsserviço de notificações.
- Centralização das métricas na infraestrutura de observabilidade do backend.
- Configuração da descoberta das instâncias do microsserviço pelo Prometheus.

#### 01/12/2026 — Terça-feira

- Implementação do dashboard consolidado de observabilidade no Grafana.
- Organização dos indicadores de saúde, desempenho e mensageria.
- Configuração dos painéis de eventos pendentes da Outbox.
- Configuração dos indicadores das filas do RabbitMQ e das DLQs.
- Inclusão de métricas de processamento do microsserviço de notificações.
- Documentação dos procedimentos de configuração e validação do dashboard.

#### 02/12/2026 — Quarta-feira

- Implementação de alertas operacionais no Prometheus e Grafana.
- Configuração de alertas de indisponibilidade, mensagens acumuladas e falhas de processamento.
- Documentação dos procedimentos de operação e validação da observabilidade.
- Criação do Docker Compose de produção do microsserviço de notificações.
- Remoção da infraestrutura local redundante de monitoramento do microsserviço.
- Atualização do README e do guia de operação do microsserviço.
- Preparação da integração da observabilidade em um ambiente centralizado.

#### 04/12/2026 — Sexta-feira

- Refatoração da suíte de testes do backend.
- Compartilhamento de uma instância PostgreSQL entre os contextos de integração, preservando o isolamento por bancos lógicos.
- Consolidação dos testes de autorização e validação das rotas.
- Melhoria da verificação dos contratos OpenAPI e JSON Schema.
- Implementação de oito jornadas E2E utilizando Playwright e a infraestrutura real do sistema.
- Separação dos testes de interface simulada e dos testes integrados.
- Configuração de fixtures e dados controlados para os testes.
- Automatização da execução integrada dos três repositórios no GitHub Actions.
- Implementação de testes de coleta de métricas após o processamento real de notificações.
- Otimização do processo de construção das imagens Docker do microsserviço.
- Registro da comparação de desempenho da suíte de testes antes e depois da refatoração.
- Atualização da documentação da estrutura dos testes E2E.

#### 05/12/2026 — Sábado

- Estabilização dos testes E2E em diferentes navegadores.
- Configuração da espera pela disponibilidade dos serviços antes da execução dos testes.
- Isolamento dos testes públicos de interface em relação à autenticação pelo Keycloak.
- Atualização das pipelines dos três repositórios.
- Adequação dos workflows para checkouts de repositórios públicos e revalidação de releases.
- Execução e documentação das medições de cobertura de código com JaCoCo.
- Consolidação dos resultados da refatoração da suíte de testes.

---

### Rangel

#### 02/12/2026 — Quarta-feira

- Consolidação das funcionalidades anteriormente desenvolvidas.
- Encerramento de 41 issues relacionadas aos módulos do backend, atribuídas a Rangel.
- Integração da versão 1.0 do frontend à branch main.
- Revisão do progresso dos módulos de autenticação, cadastro, SLA, chamados, evidências, auditoria e mensageria.

#### 03/12/2026 — Quinta-feira

- Correção dos relatórios gerenciais de cumprimento de SLA.
- Inclusão dos nomes dos clientes e técnicos nas respostas da API.
- Correção da regra de exibição do relógio de resposta quando aplicado o filtro por técnico.
- Padronização dos dados apresentados na interface e nos arquivos PDF e CSV.
- Correção do CORS para permitir a leitura do cabeçalho Content-Disposition pelo frontend.
- Implementação do endpoint GET /api/painel.
- Implementação dos indicadores gerenciais de chamados, violações de SLA e carga da equipe.
- Implementação do histórico de chamados recebidos e resolvidos nos últimos sete dias.
- Integração das telas de relatórios e do painel do gestor com as APIs reais do backend.
- Remoção dos dados fictícios do painel e dos relatórios.
- Correção da formatação dos percentuais dos relatórios PDF para português do Brasil.
- Implementação de testes automatizados das novas funcionalidades.
- Integração dos PRs de relatórios do backend e do frontend.

#### 04/12/2026 — Sexta-feira

- Implementação da task [observabilidade - 09], corrigindo lacunas identificadas na revisão da arquitetura de monitoramento.
- Integração do Alertmanager ao Docker Compose.
- Configuração do envio de alertas operacionais por SMTP.
- Inclusão de métricas do Keycloak e MinIO no Prometheus.
- Configuração da coleta autenticada das métricas do microsserviço.
- Melhoria da coleta de métricas durante indisponibilidade do banco de dados.
- Configuração de métricas de latência HTTP, incluindo o percentil P95.
- Implementação de alertas adicionais relacionados ao backend, evidências, filas e notificações.
- Implementação das tasks MS-NOT-19 e MS-NOT-20.
- Proteção do endpoint de métricas do microsserviço utilizando a permissão metrics.read.
- Correção do cenário de falha SMTP nos testes de resiliência.
- Configuração da rotação de logs do microsserviço no ambiente de produção.
- Atualização da documentação técnica e dos testes.
- Integração dos PRs de observabilidade do backend e do microsserviço.

---

### Luis Felipe

#### 02/12/2026 — Quarta-feira

- Criação da tarefa Apresentação/Slide, destinada à organização da demonstração final do Projeto Integrador.
- Organização dos requisitos exigidos pela banca DSC.
- Definição dos critérios de apresentação das funcionalidades, testes, arquitetura, escalabilidade e documentação.

#### 03/12/2026 — Quinta-feira

- Planejamento das tarefas da suíte de qualidade do FlowSLA.
- Criação das tasks TEST-01 a TEST-08, abrangendo testes unitários, integração, mensageria, E2E, desempenho, segurança, mutação, regressão e CI/CD.
- Criação da tarefa de deploy do FlowSLA.
- Definição dos requisitos de publicação, infraestrutura, segurança, persistência e observabilidade.
- Criação da task FRONTEND-36 para reformulação da página de login do Keycloak.
- Definição dos requisitos de atualização da identidade visual para a marca FLOWSLA.
- Sincronização da branch develop do frontend.

#### 04/12/2026 — Sexta-feira

- Reformulação visual da tela de acesso do FlowSLA.
- Atualização da identidade visual da página de login no frontend Angular.
- Atualização dos componentes de marca e dos estilos das telas de acesso.
- Inclusão de uma nova imagem relacionada à manutenção técnica.
- Atualização das telas de login e sessão expirada.
- Adequação dos testes E2E da interface de acesso.
- Sincronização da branch FE-36 com a develop.
- Integração das alterações visuais ao histórico da branch develop.

A personalização do tema nativo do Keycloak permanece como parte do escopo da FRONTEND-36. Os commits identificados nesta semana comprovam alterações na interface Angular, mas não comprovam, isoladamente, a conclusão do tema nativo do Keycloak.

---

## Tarefas desenvolvidas na semana

| Tarefa | Descrição | Responsável identificado | Evidência |
| --- | --- | --- | --- |
| `[relatório - 01]` | Correções na consulta de cumprimento de SLA | Gabriel Enzo e Rangel | Código integrado |
| `[relatório - 02]` | Correções na exportação de PDF e CSV | Gabriel Enzo e Rangel | Código integrado |
| `[relatório - 03]` | Implementação do painel do gestor | Rangel | Código integrado |
| `[observabilidade - 05]` | Centralizar as métricas do microsserviço | Gabriel Enzo | Código integrado |
| `[observabilidade - 06]` | Implementar dashboard consolidado no Grafana | Gabriel Enzo | Código integrado |
| `[observabilidade - 07]` | Implementar alertas operacionais | Gabriel Enzo | Código integrado |
| `[observabilidade - 08]` | Documentar e validar a operação integrada | Gabriel Enzo | Documentação e implementação |
| `[observabilidade - 09]` | Corrigir lacunas da observabilidade | Rangel | Código integrado |
| `[MS-NOT-19]` | Scrape autenticado e limpeza da observabilidade | Rangel | Código integrado |
| `[MS-NOT-20]` | Corrigir cenário SMTP nos testes de resiliência | Rangel | Código integrado |
| `[plataforma - 08]` | Refatorar e otimizar a suíte de testes | Gabriel Enzo | Testes e medições registradas |
| `[test - 01]` | Testes unitários e cobertura de código | Gabriel Enzo | Avanços e cobertura registrada |
| `[test - 02]` | Testes de integração e mensageria | Gabriel Enzo | Avanços na suíte |
| `[test - 03]` | Testes de sistema e ponta a ponta | Gabriel Enzo | Oito jornadas E2E implementadas |
| `[test - 08]` | Automatizar testes na pipeline CI/CD | Gabriel Enzo | Workflows atualizados |
| `[FRONTEND - 36]` | Reformular a página de login | Luis Felipe | Alterações visuais no Angular |
| `[deploy]` | Preparar a publicação do FlowSLA | Luis Felipe e Gabriel Enzo | Planejamento e Compose de produção do MS |
| `Apresentação/Slide` | Organizar a apresentação da banca DSC | Luis Felipe | Checklist cadastrado |

As evidências representam avanços identificados no código, documentação e issues. Não significam necessariamente a conclusão integral das tarefas ou sua movimentação para Done no Kanban.

---

## Novas tarefas cadastradas

Durante a semana, foram cadastradas 11 novas issues para organizar as atividades de qualidade, implantação e apresentação final.

| Issue | Tarefa | Descrição |
| --- | --- | --- |
| #156 | `Apresentação/Slide` | Organização da apresentação final DSC |
| #157 | `[test - 01]` | Testes unitários e cobertura de código |
| #158 | `[test - 02]` | Testes de integração e mensageria |
| #159 | `[test - 03]` | Testes de sistema e ponta a ponta (E2E/UI) |
| #160 | `[test - 04]` | Testes de carga, desempenho e escalabilidade |
| #161 | `[test - 05]` | Testes de segurança e controle de acesso |
| #162 | `[test - 06]` | Testes de mutação |
| #163 | `[test - 07]` | Testes de regressão |
| #164 | `[test - 08]` | Automatização da suíte de testes na pipeline CI/CD |
| #165 | `[deploy]` | Publicar e configurar o FlowSLA |
| #166 | `[FRONTEND - 36]` | Reformular a página de login do Keycloak |

A criação das issues foi registrada no histórico do GitHub. A implementação completa e os critérios de aceite deverão ser acompanhados individualmente.

---

## Issues encerradas durante a semana

No dia 02/12/2026, foram identificadas 41 issues encerradas no repositório backend, atribuídas a Rangel.

| Módulo | Tarefas encerradas | Quantidade |
| --- | --- | ---: |
| Autenticação | 01 a 06 | 6 |
| Plataforma | 06 | 1 |
| Auditoria | 01 | 1 |
| Outbox | 01 a 04 | 4 |
| Cadastro | 01 a 04 | 4 |
| SLA | 01 a 05 | 5 |
| Chamados | 01 a 15 | 15 |
| Evidências | 01 a 05 | 5 |
| **Total** | | **41** |

Esses encerramentos representam a consolidação administrativa de funcionalidades desenvolvidas ao longo do projeto, não necessariamente implementadas integralmente nesta semana.

---

## Avanços por repositório

### Backend

- Implementação e correção dos relatórios gerenciais.
- Disponibilização do endpoint do painel do gestor.
- Implementação dos indicadores de atividade dos chamados.
- Centralização da infraestrutura de observabilidade.
- Provisionamento do dashboard consolidado no Grafana.
- Configuração de alertas operacionais e Alertmanager.
- Integração das métricas do Keycloak, MinIO e RabbitMQ.
- Coleta autenticada das métricas do microsserviço.
- Refatoração dos testes de integração.
- Otimização da utilização do PostgreSQL nos testes.
- Configuração e medição da cobertura de código.
- Atualização da pipeline de integração contínua.

### Frontend

- Integração dos relatórios gerenciais com o backend.
- Integração do dashboard do gestor com dados reais.
- Exportação de relatórios PDF e CSV.
- Implementação do gráfico de chamados recebidos e resolvidos.
- Remoção de dados e textos demonstrativos.
- Atualização da identidade visual das telas de acesso.
- Implementação de oito jornadas E2E utilizando Playwright.
- Separação dos testes simulados e integrados.
- Estabilização dos testes em diferentes navegadores.
- Atualização da pipeline de integração contínua.
- Integração da versão 1.0 à branch main.

### Microsserviço de notificações

- Criação do Docker Compose de produção.
- Centralização da observabilidade no Prometheus do backend.
- Remoção da infraestrutura redundante de monitoramento.
- Proteção dos endpoints de métricas.
- Correção dos testes de resiliência SMTP.
- Validação de métricas após o processamento real de notificações.
- Configuração da rotação de logs.
- Atualização dos testes e documentação operacional.
- Otimização da construção das imagens Docker.
- Integração dos testes E2E entre os repositórios.

---

## Testes e qualidade de software

A semana apresentou avanços significativos na estrutura de testes automatizados, especialmente na otimização dos testes de integração do backend e na implementação dos testes ponta a ponta.

### Resultados dos testes do backend

| Indicador | Antes da refatoração | Depois da refatoração |
| --- | ---: | ---: |
| Testes aprovados | 568 | 570 |
| Tempo de execução | 14 min 54 s | 8 min 33 s |
| Inicializações do PostgreSQL | 18 | 1 |
| Cobertura de instruções JaCoCo | 97,71% | 97,71% |

A refatoração proporcionou uma redução aproximada de 42,6% no tempo de execução da suíte, mantendo a cobertura de instruções registrada e ampliando a quantidade de testes aprovados.

Também foi validada a execução dos 570 testes em ordem inversa, com o objetivo de verificar o isolamento entre os cenários.

### Testes ponta a ponta

Foram implementadas oito jornadas E2E utilizando Playwright e a infraestrutura real do FlowSLA.

Entre os cenários contemplados estão:

- Autenticação pelo Keycloak.
- Acesso e saída do portal do gestor.
- Cadastro de empresas, políticas de SLA e contratos.
- Cadastro e inativação de técnicos.
- Fluxos de chamados.
- Reabertura e cancelamento de chamados.
- Consulta dos relatórios gerenciais.
- Exportação de relatórios com dados reais.

### Integração contínua

- Atualização dos workflows do GitHub Actions.
- Execução de testes integrados envolvendo os três repositórios.
- Preparação automática da infraestrutura necessária aos testes.
- Validação da disponibilidade dos serviços antes da execução das jornadas.
- Revalidação de releases.
- Otimização das etapas de construção das imagens Docker.

A implementação das jornadas e dos workflows foi identificada no código. A aprovação de todas as execuções integradas da pipeline não foi confirmada neste levantamento.

---

## Dificuldades encontradas

- Divergências entre os valores apresentados nos relatórios e as regras de filtragem por técnico.
- Formatação inadequada dos percentuais nos documentos PDF.
- Restrições de CORS na leitura dos nomes dos arquivos exportados.
- Necessidade de substituir os dados fictícios do frontend por dados reais.
- Redundância da infraestrutura de observabilidade.
- Falhas nos cenários de testes relacionados ao SMTP.
- Tempo elevado de execução dos testes de integração.
- Inicializações repetidas de instâncias PostgreSQL nos testes.
- Esgotamento de conexões durante as primeiras execuções da suíte refatorada.
- Instabilidade dos testes E2E durante a inicialização dos serviços.
- Necessidade de padronização das pipelines dos três repositórios.

## Soluções adotadas

- Centralização das regras de cálculo e filtragem dos relatórios.
- Padronização da formatação para português do Brasil.
- Exposição controlada do cabeçalho Content-Disposition.
- Integração do frontend com as APIs reais.
- Centralização do Prometheus e Grafana na infraestrutura principal.
- Implementação do Alertmanager e ampliação dos alertas operacionais.
- Autenticação da coleta de métricas pelo Keycloak.
- Compartilhamento da instância PostgreSQL nos testes, preservando o isolamento dos bancos lógicos.
- Ajuste das configurações de conexões ociosas nos testes.
- Utilização de fixtures e verificações de disponibilidade nos testes E2E.
- Atualização dos workflows do GitHub Actions.

---

## Métricas de desenvolvimento

### Commits por repositório

| Repositório | Commits na develop |
| --- | ---: |
| Backend | 19 |
| Frontend | 17 |
| Microsserviço de notificações | 9 |
| **Total** | **45** |

### Distribuição dos commits por integrante

| Integrante | Backend | Frontend | Microsserviço | Total |
| --- | ---: | ---: | ---: | ---: |
| Gabriel Enzo | 13 | 9 | 7 | 29 |
| Rangel | 6 | 4 | 2 | 12 |
| Luis Felipe | 0 | 4 | 0 | 4 |
| **Total** | **19** | **17** | **9** | **45** |

A contagem considera os commits identificados no histórico das branches develop, incluindo commits de merge. Atividades de planejamento, revisão, documentação externa e organização das tarefas não são integralmente representadas por essa métrica.

### Pull requests integrados

| Repositório | Pull Request | Descrição | Branch de destino |
| --- | --- | --- | --- |
| Backend | #153 | Relatórios gerenciais | develop |
| Backend | #155 | Observabilidade centralizada | develop |
| Frontend | #14 | Integração dos relatórios e painel do gestor | develop |
| Microsserviço | #5 | Observabilidade e preparação da implantação | develop |
| Frontend | #13 | Versão 1.0 | main |

Foram identificados quatro pull requests mesclados na develop e um pull request adicional de release mesclado na main.

---

## Próximos passos

- Concluir a publicação do FlowSLA na infraestrutura Azure.
- Validar o ambiente publicado e suas configurações de segurança.
- Concluir a personalização do tema nativo de login do Keycloak.
- Consolidar a execução automatizada dos testes E2E.
- Executar os testes de carga, desempenho e escalabilidade.
- Implementar ou consolidar os testes de mutação.
- Ampliar os testes de regressão e segurança.
- Validar o funcionamento dos alertas e dashboards no ambiente publicado.
- Consolidar os relatórios de cobertura e desempenho.
- Finalizar a apresentação de slides e o roteiro de demonstração da banca DSC.
- Atualizar os diagramas arquiteturais C4, ADRs, README e diário de bordo.

---

## Referências

### Repositórios

- [Backend - develop](https://github.com/gestao-SLA-prestadoras-de-servico/backend/tree/develop)
- [Frontend - develop](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/tree/develop)
- [MS Notifications - develop](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/tree/develop)
- [Kanban do projeto](https://github.com/orgs/gestao-SLA-prestadoras-de-servico/projects/2/views/1)

### Pull requests

- [Backend #153 - Relatórios gerenciais](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/153)
- [Backend #155 - Observabilidade](https://github.com/gestao-SLA-prestadoras-de-servico/backend/pull/155)
- [Frontend #13 - Versão 1.0](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/13)
- [Frontend #14 - Relatórios e painel do gestor](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/pull/14)
- [MS Notifications #5 - Observabilidade](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/pull/5)

### Testes e implementações

- [Refatoração e resultados dos testes do backend](https://github.com/gestao-SLA-prestadoras-de-servico/backend/blob/a194abcc8e760a72394ca5c9319b51dc6987418c/docs/testes/plataforma/plataforma-08-refatorar-testes.md)
- [Implementação dos testes E2E](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/5a468fb7e2a96813afcc9959b49e4fc7d88519ae)
- [Atualização visual da tela de acesso](https://github.com/gestao-SLA-prestadoras-de-servico/frontend/commit/2bea6a93ee0acdc50cb6f5884eda895888079d6c)
- [Correções da observabilidade](https://github.com/gestao-SLA-prestadoras-de-servico/backend/commit/a7778949b1ad94d7c55d43eb8610bf8f2b65b478)
- [Correções de segurança e resiliência do microsserviço](https://github.com/gestao-SLA-prestadoras-de-servico/ms-notifications/commit/42c99da46bd49040bd5989607b2425e8f1cd1a59)

---

## Considerações finais

A Semana 13 representou uma etapa importante de consolidação do FlowSLA, com a integração das funcionalidades gerenciais, aprimoramento da observabilidade, melhoria da experiência visual e evolução da qualidade do software.

A equipe avançou na preparação do sistema para a publicação e apresentação final do Projeto Integrador, priorizando a integração real dos serviços, a confiabilidade dos testes, o monitoramento operacional e a geração de evidências técnicas.

Os resultados registrados demonstram melhorias na eficiência da suíte de testes e na maturidade da arquitetura, contribuindo para o atendimento dos requisitos exigidos pela disciplina de Desenvolvimento de Sistemas Corporativos.