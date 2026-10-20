# Resumo Semanal — Semana 5 (04/10/2026 a 10/10/2026)

## 📌 Alinhamentos e Definições de Regras de Negócio

### Permissões, Papéis de Usuário e Arquitetura B2B/SaaS
* **Proposta Inicial vs. Ajustes:** Discussão sobre o nível de controle do Admin e do Gestor para otimizar o fluxo de aprovações.
* **Modelo B2B/SaaS Proposto (Onboarding Gerenciado):**
  * **Sem Auto-Cadastro:** Remoção de cadastro público e aberto. O acesso passa a ser centralizado e controlado.
  * **Super Admin:** O responsável pela plataforma realiza o cadastro inicial das empresas contratantes e de seus respectivos Gestores.
  * **Gestor (Tenant/Empresa):** O Gestor assume o gerenciamento interno, ficando responsável por vincular seus Téknicos e cadastrar seus Clientes.
* **Hierarquia de Permissões Definida:**
  * **Super Admin:** Pode conceder permissões para Gestor, Técnico e Cliente.
  * **Gestor:** Pode conceder permissões para Técnico e gerenciar Clientes.

---

## 🎨 Diagramas, Design System e Documentação (05/10/2026)

* **Luis:** Correção dos diagramas do projeto e ajuste do modelo C4 com base nos feedbacks recebidos dos professores.
* **Rangel:** 
  * Criação de artefato e documentação do **Design System** para orientar a implementação do front-end.
  * Elaboração da documentação para o **Mapeamento de Rotas**.

---

## 💻 Desenvolvimento (08/10/2026)

* **Luis:** Início do desenvolvimento da *Landing Page* do projeto.