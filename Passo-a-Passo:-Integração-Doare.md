## Criar uma widget no banco de dados com tipo Doare

- Você precisa do ID de uma Mobilização criada;
- Caso já exista uma Campanha na Doare você pode adicionar o nome dela no `settings.doare`;

```
INSERT INTO public.widgets(
  settings, kind, created_at, updated_at, sm_size, md_size, lg_size, mobilization_id
)
VALUES (
  -- Nome da Campanha Doare
  '{"doare": { "campanha": "nome da campanha" }}'::jsonb,
  'doare',
  NOW(), NOW(),
  12, 6, 6,
  -- ID da Mobilização
  7236
);
```

Após a Criação ou Atualização do campo `kind` da Widget no Banco de Dados um [Workflow](https://n8n.bonde.org/workflow/W0Nkadkl0irSTdrD) será acionado pelo Hasura e encadear as integrações com ferramentas de Comunicação como por exemplo Action Network.