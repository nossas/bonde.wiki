## Diagrama de Arquitetura Proposta BONDE Comunidades (Circle.so)

```mermaid
flowchart TD
    subgraph "External Users"
        U1[Usuário Final<br/>Aluno/Instrutor]
        U2[Administrador]
    end

    subgraph "Authentication & SSO"
        K[Keycloak<br/>Identity Provider]
    end

    subgraph "SaaS Platform"
        C[Circle.so<br/>- Cursos<br/>- Comunidade<br/>- Automações via Webhooks/API]
    end

    subgraph "Event-Driven Integration"
        E1[Eventos Personalizados<br/>no Circle]
        E2[Webhooks]
        E3[API Circle]
    end

    subgraph "Internal Systems (Optional/Future)"
        DB[(Database<br/>de Negócio)]
        S[Serviços Customizados]
    end

    %% User flows
    U1 -->|Login SSO| K
    U2 -->|Admin Access| K
    K -->|SAML/OIDC| C
    
    %% Internal integration
    E1 -->|Triggers| E2
    E2 -->|POST JSON| S
    E3 -->|Sync Data| DB
    
    %% Styling
    style K fill:#b3e0ff,stroke:#0066cc
    style C fill:#d9f2d9,stroke:#2d8659
    style E1 fill:#fff2cc,stroke:#cc9900
```

## Diagrama de fluxo de Autenticação SSO

```mermaid
sequenceDiagram
    participant U as Usuário
    participant C as Circle.so
    participant K as Keycloak

    U->>C: Acessa /login
    C->>U: Redireciona para Keycloak
    U->>K: Insere credenciais
    K->>U: Valida e redireciona com code
    U->>C: Envia code
    C->>K: Troca code por token
    K->>C: Retorna id_token, access_token
    C->>U: Login concluído, sessão criada
```