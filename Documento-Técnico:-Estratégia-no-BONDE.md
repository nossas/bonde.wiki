## Visão Geral
O BONDE é uma plataforma de mobilização social baseada em uma arquitetura de micro-serviços. O core do sistema gira em torno de CTAs (Call to Action), organizados através de Campanhas e Widgets. Estratégias são variações específicas da lógica de CTA, reutilizáveis e isoladas, mas devem respeitar a estrutura do core.

Este documento detalha a arquitetura técnica proposta para a implementação e integração de novas estratégias dentro do BONDE.

---

## Componentes Principais

### 1. Widget
- Contém um campo `settings` (JSONB) para armazenar configurações específicas de estratégias.
- Está vinculado a uma Campanha e, indiretamente, a uma Comunidade.
- Contém um campo `exported_at` (Datetime) hoje sendo usado na interface de exportar CSV BONDE e como forma de resincronizar uma Ação na Action Network.

### 2. Estratégia
- Módulo de lógica de CTA que pode ser renderizado no frontend e possuir sua própria API.
- Comportamento headless: separa lógica da apresentação.

### 3. Comunidade
- Responsável por gerenciar credenciais, contas e integrações externas.
- Fornece escopo para dados sensíveis e segregação multi-tenant.

---

## Arquitetura Técnica

### Interface de Configuração
- Responsável por editar os parâmetros armazenados no campo `settings` da Widget.
- Pode ser integrada ao painel de administração do BONDE ou acessada via API externa.
- As configurações são centralizadas no BONDE.

### Interface de Renderização
- Componente React independente (ex: `<StrategyRunner />`) que recebe configurações e executa a estratégia.
- Agnóstico ao framework do BONDE; compatível com React e Next.js.
- Permite definição de componente de pós-ação via prop ou configuração (ex: `post_action_component`).

### API da Estratégia
- Serviço isolado, exposto via HTTP (REST ou GraphQL).
- Permite ler e alterar configurações, além de registrar interações.
- Autenticação simplificada por chave de acesso (token API por Comunidade).
- A estratégia acessa configurações armazenadas no BONDE (ex: `email_target`).

### Biblioteca React
- Biblioteca pública que consome a API da estratégia.
- Responsável por renderizar UI baseada na configuração recebida.
- Encapsula lógica de submissão, validação e redirecionamento pós-ação.

### Registro de Ação
- Toda submissão da estratégia deve resultar em um `POST /activist_actions` no BONDE.
- A integração pode ser feita pela própria biblioteca React ou pela API da estratégia.

---

## Estrutura de Dados

### `widgets.settings`
```json
{
  "strategy": "petition",
  "strategy_config": {
    "title": "Assine essa causa",
    "integration_id": "mailchimp:community-id",
    "post_action_component": "ThankYouModal",
    "email_target": "deputado@example.org"
  }
}
```

### `activist_actions`
```json
{
  "widget_id": "widget-uuid",
  "activist_id": "user-uuid",
  "strategy": "petition",
  "payload": {
    "email": "user@example.org",
    "name": "Maria Silva"
  }
}
```

---

## Próximos Passos
- Definir contrato JSON de configuração da estratégia.
- Implementar uma biblioteca React padrão para renderização e submissão.
- Criar exemplo de estratégia standalone com sua própria API.
- Definir políticas de chave de acesso por Comunidade.

---

## Considerações Finais
Esta proposta visa equilibrar isolamento de funcionalidades, reusabilidade e integração com os módulos centrais do BONDE. A flexibilidade na renderização e separação da lógica garante que diferentes estratégias possam evoluir de forma independente sem comprometer a integridade da plataforma principal.
