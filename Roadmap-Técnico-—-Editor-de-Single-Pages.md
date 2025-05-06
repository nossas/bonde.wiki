## 🎯 Visão Geral

O Editor de Single Pages conecta estratégias do produto a sites públicos em formato de formulários e rich text. Atualmente, sofre com problemas estruturais que dificultam sua evolução:

- **Fragmentação**: duas aplicações — editor (CRA) e render (NextJS)
- **Acoplamento**: rich text baseado em fork do Slate.js
- **Rigidez**: estrutura de dados pouco flexível e difícil de evoluir
- **Manutenção**: deploys e testes dificultados pela separação

---

## 🗺️ Fase 1: Diagnóstico e Groundwork (Q2 2025)

| Iniciativa                                      | Objetivo                                           | Impacto          | Complexidade |
|------------------------------------------------|----------------------------------------------------|------------------|--------------|
| Mapear estrutura atual de dados e seus acoplamentos | Entender limitações da modelagem atual           | Entendimento     | Baixa        |
| Levantar dependências entre CRA e NextJS        | Avaliar caminhos de unificação ou encapsulamento  | Organização      | Média        |
| Avaliar alternativas ao Slate (Tiptap, Lexical, EditorJS) | Planejar migração para editor mais moderno     | Evolutividade    | Média        |
| Iniciar logging estruturado de uso              | Identificar funcionalidades mais utilizadas       | Observabilidade  | Baixa        |

---

## 🗺️ Fase 2: Modularização e Evolução do Editor (Q3 2025)

| Iniciativa                                      | Objetivo                                           | Impacto          | Complexidade |
|------------------------------------------------|----------------------------------------------------|------------------|--------------|
| Criar biblioteca compartilhada de componentes   | Compartilhamento entre CRA e NextJS               | Sustentação      | Alta         |
| Substituir Slate por editor modular             | Reduzir acoplamento e facilitar extensões         | Manutenibilidade | Alta         |
| Criar lib de renderização compartilhada         | Unificar visualização das páginas renderizadas    | Consistência     | Média        |
| Refatorar estrutura de dados para separar layout e conteúdo | Melhorar flexibilidade do editor         | Flexibilidade    | Alta         |

---

## 🗺️ Fase 3: Entrega Unificada e Nova Experiência (Q4 2025 – Q1 2026)

| Iniciativa                                      | Objetivo                                           | Impacto          | Complexidade |
|------------------------------------------------|----------------------------------------------------|------------------|--------------|
| Migrar editor para aplicação unificada (NextJS AppDir ou monorepo) | Facilitar deploy e manutenção              | Produtividade    | Alta         |
| Adotar schema JSON para definição de blocos    | Permitir criação de novos tipos facilmente         | Escalabilidade   | Alta         |
| Lançar nova UI/UX para edição e preview         | Melhorar experiência do usuário final              | Usabilidade      | Média        |
| Iterar tipos de blocos com base em métricas de uso | Garantir priorização baseada em dados         | Inteligência     | Média        |

---

## 📌 Resultado Esperado

Ao final do roadmap, o editor será:

- Unificado em stack moderna
- Modular e sustentável
- Extensível via blocos configuráveis
- Preparado para evoluir com base em dados de uso

---

## ✅ Próximos Passos

1. Escrever documento de arquitetura atual e proposta
2. Definir responsáveis técnicos e lideranças envolvidas
3. Priorizar itens conforme impacto e capacidade do time
