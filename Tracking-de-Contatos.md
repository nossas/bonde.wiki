## Os Três Pilares da Estratégia de Enriquecimento

| Pilar         | O que é                                                   | Onde fica             | Exemplo  |
|---------------|-----------------------------------------------------------|-----------------------|----------|
| **Temporalidade** | Registrar quando algo aconteceu e qual foi a sequência    | **Campos Personalizados** | `First UTM Source`, `Last UTM Source`, `First Date` |
| **Histórico**     | Registrar que algo aconteceu, independente de quando      | **Tags Cumulativas**      | `Campanha: live_001`, `Fonte: instagram`, `Evento: Inscrito` |
| **Estado**        | Registrar a situação atual do contato                     | **Tags de Estado**        | `Status: Lead`, `Status: Cliente`, `Status: Inativo` |


### Temporalidade: Campos Personalizados

**Objetivo:** Saber a ordem dos eventos e como o contato evoluiu ao longo do tempo.

**Regras de Ouro**

| Regra | Aplicação |
|-------|-----------|
| First nunca é sobrescrito | Quando o contato é criado, `First UTM Source` recebe o valor. Nunca mais é alterado. |
| Last sempre é atualizado | A cada nova interação, `Last UTM Source` recebe o valor mais recente. |
| Datas acompanham | `First Contact Date` e `Last Activity Date` sempre registrados. |
| Jornada é opcional | Campo concatenado que mostra a trajetória: `[First: Instagram] → [Last: Google] → [Evento: Comprou]` |

**Exemplos de campos**

```javascript
// Primeiro contato (first-touch)
First UTM Source
First UTM Medium
First UTM Campaign
First Ponto de Captura
First Evento
First Contact Date

// Último contato (last-touch)
Last UTM Source
Last UTM Medium
Last UTM Campaign
Last Ponto de Captura
Last Evento
Last Activity Date

// Jornada (opcional)
Jornada Concatenada
```

### Histórico: Tags Cumulativas

**Objetivo:** Registrar que um contato passou por determinado evento ou pertenceu a determinada campanha, sem se preocupar com ordem.

**Regras de Ouro**

| Regra | Aplicação |
|-------|-----------|
| Só adiciona, nunca remove | Uma vez que o contato tem a tag `Campanha: live_001`, ela fica para sempre. |
| Sem condicionais entre si | Um contato pode ter `Campanha: live_001` E `Campanha: live_002` ao mesmo tempo. |
| Representam fatos | "Este contato já se inscreveu em uma live" – não importa qual. |
| Formato consistente | Use um padrão: `Categoria: Valor` (ex: `Fonte: instagram`, `Campanha: black_friday`) |

**Exemplos de Tags Cumulativas**

```javascript
// Fontes (cumulativo)
Fonte: instagram
Fonte: google
Fonte: facebook

// Campanhas (cumulativo)
Camp: live_001
Camp: live_002
Camp: ebook_001

// Eventos (cumulativo)
Evento: Inscrito
Evento: Download
Evento: Comprou
Evento: Abriu Email

// Pontos de captura (cumulativo)
Ponto: Formulário Lead
Ponto: Pop-up Saída
Ponto: Checkout
```

### Estado: Tags de Estado

**Objetivo:** Saber em qual estágio do funil o contato se encontra AGORA.

**Regras de Ouro**

| Regra | Aplicação |
|-------|-----------|
| Mutualmente exclusivas | Um contato só pode ter UMA tag de estado por categoria. |
| São removidas quando o estado muda | Quando o contato vira cliente, a tag Status: Lead é removida. |
| Representam situação atual | "Este contato é um cliente ativo agora" – não importa como ele chegou. |
| Categorias bem definidas | Defina quais categorias de estado você vai usar (Status, Stage, etc.) |

**Exemplo de Tags de Estado**

```javascript
// Status (apenas uma)
Status: Lead          // ainda não qualificado
Status: Lead Qualificado  // já demonstrou interesse relevante
Status: Cliente       // já comprou
Status: Inativo       // não abre emails há 6 meses

// Stage no funil (apenas uma)
Stage: Awareness      // conheceu a marca agora
Stage: Consideration  // já baixou material, está avaliando
Stage: Decision       // está perto de comprar
Stage: Client         // já é cliente

// Nível (apenas uma, se aplicável)
Nível: Bronze
Nível: Prata
Nível: Ouro
```

## Como os Três Pilares se Relacionam

### Exemplo: Jornada de um Contato

**Momento 1: Lead novo via Instagram Live**

```javascript
// Campos Personalizados (Temporalidade)
First UTM Source: instagram
Last UTM Source: instagram
First Evento: Inscrito
First Contact Date: 20/03/2026

// Tags Cumulativas (Histórico)
+ Fonte: instagram
+ Camp: live_001
+ Evento: Inscrito
+ Ponto: Formulário Lead

// Tags de Estado (Atual)
Status: Lead
Stage: Awareness
```

**Momento 2: Mesmo lead clica em anúncio do Google e baixa ebook**

```javascript
// Campos Personalizados (Temporalidade)
First UTM Source: instagram (não muda)
Last UTM Source: google (atualiza)
Last Evento: Download
Last Activity Date: 25/03/2026

// Tags Cumulativas (Histórico)
+ Fonte: google (adiciona, não remove a anterior)
+ Camp: ebook_001
+ Evento: Download
+ Ponto: Ebook Landing

// Tags de Estado (Atual)
Status: Lead Qualificado (muda de Lead para Lead Qualificado)
Stage: Consideration (muda de Awareness para Consideration)
```

**Momento 3: Lead faz compra no checkout externo**

```javascript
// Campos Personalizados (Temporalidade)
First UTM Source: instagram (não muda)
Last UTM Source: google (pode ser que a compra veio de email, não de clique)
Last Evento: Comprou
Last Activity Date: 01/04/2026

// Tags Cumulativas (Histórico)
+ Evento: Comprou
+ Produto: Ebook Premium

// Tags de Estado (Atual)
Status: Cliente (remove Lead Qualificado, adiciona Cliente)
Stage: Client (remove Consideration, adiciona Client)
```

## Visualização: O que cada Pilar responde

| Pergunta do Time | Pilar que Responde | Onde Buscar |
|-------|---------|-------|
| "Como esse lead chegou pela primeira vez?" | Temporalidade | `First UTM Source` |
| "Qual foi a última interação antes da compra?" | Temporalidade | `Last UTM Source` + `Last Evento` |
| "Esse lead já participou de alguma live?" | Histórico	Tags cumulativas | `Campanha: live_*` |
| "Esse lead já comprou alguma coisa antes?" | Histórico | Tag `Evento: Comprou` |
| "O que fazer com esse lead agora?" | Estado | `Status: Lead` ou `Status: Cliente` |
| "Em que etapa do funil ele está?" | Estado | `Stage: Awareness` ou `Stage: Consideration` |

## Decisões Estratégicas que precisamos definir

**1. Quais categorias de tags cumulativas vamos usar?**

- Fonte: (instagram, google, facebook, etc.)
- Camp: (live_001, ebook_001, black_friday, etc.)
- Evento: (inscrito, download, comprou, abriu_email)
- Ponto: (formulário_lead, popup, checkout)

**2. Quais estados vamos definir?**

- Status: (Lead, Lead Qualificado, Cliente, Inativo)
- Stage: (Awareness, Consideration, Decision, Client)
- Outros: ___________

**3. Quais campos de first/last vamos usar?**

- UTM Source, Medium, Campaign
- Ponto de Captura
- Evento
- Data

**4. Qual será a regra para mudança de estado?**

- Download de material → Lead Qualificado
- Assistiu live → Lead Qualificado
- Comprou → Cliente
- 6 meses sem abrir email → Inativo