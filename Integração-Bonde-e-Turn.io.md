# 📌 Estratégia de Campos Customizados no Turn.io (Substituindo Tags)

## 🎯 Cenário

Você possui um sistema em que:

- Usuários preenchem formulários que representam **ações** em diferentes campanhas.
- Cada ação é associada a uma **campanha**, tem um **tipo** e um **ID único**.
- As ações são enviadas para o Turn.io, que transforma os dados em **contatos (pessoas)**.

### Exemplo de histórico do mesmo contato:

| Data       | Campanha | Tipo de Ação | ID da Ação |
|------------|----------|--------------|------------|
| 2025-04-01 | X        | Doação       | 1          |
| 2025-04-20 | Y        | Doação       | 4          |
| 2025-05-05 | X        | Pressão      | 1          |

---

## ✅ Estratégia com Campos Customizados

Use os seguintes campos no Turn.io para armazenar os dados relevantes:

- `ultima_campanha_id`
- `ultima_acao_tipo`
- `ultima_acao_id`
- `ultima_acao_data`
- `temas_participou` (ex: `educacao,meio_ambiente`)
- `campanhas_participou` (ex: `X,Y`)
- `acoes_historico` (ex: `2025-04-01|X|doacao|1;2025-04-20|Y|doacao|4`)

**ATENÇÃO:** Toda informação histórica deve ser preparada na origem (BONDE) e então atualizada e sobrescrita no destino (Turn.io)

---

## 🧪 Exemplo de Payload JSON para Atualização

```json
{
  "contacts": [
    {
      "urn": "whatsapp:+5531991177656",
      "name": "Igor",
      "surname": "Santos",
      "fields": {
        "ultima_campanha_id": "X",
        "ultima_acao_tipo": "pressao",
        "ultima_acao_id": "1",
        "ultima_acao_data": "2025-05-05",
        "campanhas_participou": "X,Y",
        "temas_participou": "educacao,meio_ambiente",
        "acoes_historico": "2025-04-01|X|doacao|1;2025-04-20|Y|doacao|4;2025-05-05|X|pressao|1"
      }
    }
  ]
}
```

---

## 🔁 Fluxo de Atualização a Cada Nova Ação

1. Atualize os campos `ultima_*`
2. Adicione à lista `campanhas_participou` (sem duplicar)
3. Adicione ao `acoes_historico` no formato `data|campanha|tipo|id`

---

## 📍 Vantagens

- Total controle via API (JSON ou CSV)
- Compatível com filtros e automações do Turn.io
- Substitui a necessidade de "tags" que **não são suportadas oficialmente via API**

# 📌 Integração automática do Bonde com Turn.io

## Visão Geral

Essa integração permite que campanhas criadas no Bonde possam se conectar automaticamente ao TurnIO, possibilitando ações de comunicação via WhatsApp com os ativistas que participarem da campanha.

Quando ativada, toda ação registrada em uma campanha (como doação, pressão por e-mail ou pressão por telefone) gera também um registro no TurnIO, mantendo sincronizados os dados dos ativistas.

A automação é realizada via n8n, que valida se a campanha tem a integração habilitada e envia os dados para o TurnIO.

## Fluxo de Integração

1. Criação da campanha no Bonde

* O mobilizador marca a opção "Ativar integração TurnIO" no widget da campanha.

2. Registro no Banco de Dados

* Essa opção é salva no Postgres (tabela widget) em um campo jsonb contendo todas as informações necessárias para integração.

* Inclui:

  * turnio_integration: flag booleana indicando se está ativo.

  * custom_field: nome do campo que será criado no TurnIO.

  * metadados úteis (ex: data de criação, versão da integração).

* Exemplo de estrutura JSON dentro do campo settings da tabela Widget:
```json
{
  "turnio": {
    "campaign_name": "Campanha Educação Já",
    "custom_field": "campanha_educacao_ja",
    "created_at": "2025-09-05T10:00:00Z"
  }
}
```

3. Criação de Campo Customizado no TurnIO

* O n8n, ao detectar que a campanha tem integração ativa, usa o valor salvo em custom_field para criar um campo no TurnIO via API. Isso garante que o nome é único e previsível.

4. Fluxo via n8n

* Sempre que uma pessoa realiza uma ação (doação, pressão por e-mail/telefone etc.):

* O n8n consulta o banco (widget.turnio_integration e turnio_metadata.custom_field).

* Se a integração estiver habilitada, o n8n envia os dados para o TurnIO.

* O campo customizado da campanha é atualizado com o ID da widget e os dados do ativista.