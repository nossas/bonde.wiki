# 🧩 Documentação dos Fluxos de Integração — Hasura Events + N8N

Este documento descreve a arquitetura dos fluxos de integração utilizados no sistema, baseados na combinação de **Hasura Events** com **N8N**. Aqui estão detalhados os conceitos principais e a documentação de cada fluxo envolvido nas integrações de dados e automações.


## 🔧 Arquitetura Utilizada

- **Hasura Events**: Utilizado para escutar alterações (insert, update, delete) em tabelas do banco de dados PostgreSQL e disparar Webhooks automaticamente para sistemas externos — neste caso, para o N8N.
- **N8N**: Ferramenta de automação low-code que recebe os Webhooks do Hasura e executa workflows integrando múltiplos serviços (ex: CRMs, plataformas de mobilização, serviços de comunicação, entre outros).


## 🧠 Conceitos-Chave

### 🔁 Fluxo
Um **fluxo** representa um processo automatizado criado no N8N. Ele é composto por etapas (nodos) que recebem dados, transformam e os enviam para outros sistemas.

### 🟢 Origem do Evento
A **origem** é o gatilho que inicia um fluxo. Pode ser um **evento de insert/update** no Hasura, ou a execução de outro fluxo N8N que repassa os dados.

### ⚙️ Processamento
Após disparado, o N8N processa o evento conforme a lógica definida nos nodos do fluxo: normalizações, agregações, chamadas a APIs externas, envios de mensagens, etc.


## 🔗 Lista de Fluxos Documentados

### 🧷 Trigger Hasura PostgreSQL
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/W0Nkadkl0irSTdrD)
- **Descrição**: Webhook usado para receber eventos disparados por Hasura Event Triggers.
- **Origem do Evento**: Hasura Events nas seguintes tabelas
  - `public.widgets`: **INSERT** e **UPDATE** (somente quando o campo kind é alterado)
  - `analyze.activist_actions`: **INSERT**

---

### 📣 Criar uma Campanha na Action Network
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/7q8CNpclyk4heJay)
- **Descrição**: Criar automaticamente uma campanha na Action Network a partir de eventos recebidos.
- **Origem do Evento**: Fluxo `Trigger Hasura PostgreSQL`

---

### 🪧 Criar uma Ação de Ativista na Action Network
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/ac9RNn16aWNqIVY4)
- **Descrição**: Criar automaticamente uma ação de ativista na Action Network com base nos dados recebidos.
- **Origem do Evento**: Fluxo `Trigger Hasura PostgreSQL`

---

### 🔄 Normalizar Ações de Widgets em Ações de Ativistas (PLIP, Form, Pressure, Busao0800, Donation)
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/rAJiKVrLFtgaIAJB)
- **Descrição**: Este fluxo foi originalmente responsável por todo o ciclo de integração — desde a normalização dos dados das ações das widgets até o processamento completo e envio para serviços externos. Atualmente, sua função foi reduzida apenas à etapa de normalização, com a expectativa de ser gradualmente descontinuado em favor de fluxos mais especializados e distribuídos.
- **Origem do Evento**: Hasura Events (INSERT) nas tabelas:
  - `plips`: **webhook-an-plips**
  - `form_entries`: **webhook-an-form_entries**
  - `activist_pressures`: **webhook-an-activist_pressures**
  - `widget_actions`: **webhook-an-widget-actions**
  - `donations`: **webhook-an-donations**

---

### 📎 Agregar informações na PLIP
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/2Km2LzHAIfS4ytJ2)
- **Descrição**: Agrega dados contextuais às ações da widget **PLIP**, utilizando informações de tabelas relacionadas. Esse fluxo é utilizado nas integrações com ferramentas de comunicação.
- **Origem do Evento**: Fluxo `Criar uma Ação de Ativista na Action Network`

---

### 🎁 Integração Doare
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/P8cWgiDr4qHrRt39)
- **Descrição**: Integrado dados de doação vinda da plataforma Doare aos dados de Ações de Ativistas do BONDE.
- **Origem do Evento**: Schedule Trigger `Todo dia 2:00am`

---

### 🎁 Integração Turn.io
- **Link**: [Ver fluxo no N8N](https://n8n.bonde.org/workflow/i1AoNYrwQU3gt6K3)
- **Descrição**: Esse fluxo integra os contatos de ativistas que fizeram alguma ação em uma widget que está configurada para integrar automaticamente com a Turn.io
- **Origem do Evento**: Activist Action

---

## 📌 Notas Finais

- Todos os fluxos utilizam o ambiente [n8n.bonde.org](https://n8n.bonde.org).
- Os eventos são centralizados via Hasura, permitindo rastreabilidade e reprocessamento se necessário.
- Recomenda-se a criação de alertas e logs por fluxo para garantir observabilidade e recuperação em caso de falhas.
