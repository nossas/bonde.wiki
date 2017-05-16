# Fluxo de organização do GH Projects
Descrição de como as issues serão organizadas e a responsabilidade de cada coluna no kanban GH Projects.

## Issues
As issues serão divididas por funcionalidade e, subdivididas por milestones.

Exemplo:
- **Funcionalidade**: Activists Management (Base de Usuários)
- **Milestone**
  - **Title**: v0.6 (próxima minor version, versão atual: v0.5.3)
  - **Description**: Activists Management

Em tese, cada milestone possui seu respectivo kanban no Projects do GH. Para o exemplo acima, temos o project no GH Projects da seguinte forma:

- **GH Projects**
  - **Title**: v0.6 - Activists Management (padrão: vX.X - Feature Name)
  - **Description**: Link ou qualquer referência para a funcionalidade.

### Tasks
As tarefas de cada issue podem ser descritas em forma de checklist usando o padrão de markdown:

```mardown
# Tarefas
- [ ] task
- [x] task
- [ ] task
  - [ ] subtask
  - [ ] subtask
  - [ ] subtask
- [ ] task
```

Gerando algo do tipo:
# Tarefas
- [ ] task
- [x] task
- [ ] task
  - [ ] subtask
  - [ ] subtask
  - [ ] subtask
- [ ] task

## Colunas
Nome, descrição e responsabilidade de cada coluna no Projects do GH

### backlog
Coluna responsável por manter as issues que precisam ser feitas.

### in-progress
Coluna responsável por manter as issues que estão em progresso. (O ideal é que cada desenvolvedor esteja responsável por apenas uma issue por vez)

### ready
Coluna responsável por manter as issues que estão **prontas** porém, que ainda estão aguardando aprovação e merge para a branch develop.

### done
Coluna responsável por manter as issues que estão **feitas**. Ou seja, branches que resolvem suas respectivas issues já foram feitas o merge para a branch develop. Nessa coluna também será possível identificar quais issues já foram para a branch master (produção), apenas observando quais estão marcadas como **closed**

### pull-requests
Coluna responsável por manter todos os PR's abertos que possuem relação com a atual funcionalidade. Essa coluna é importante pois, como temos um padrão de, todo PR que abrimos descrevermos um **How to test**, ou seja, como testar aquele pequeno pedaço da funcionlidade desenvolvida, fica bem fácil saber o que tem que ser testado para que toda a funcionlidade seja aceita. Por exemplo, se existem 5 PR's que já foram aceitos e suas respectivas branches mergeadas para a branch develop, para fazermos um QA completo da funcionlidade, podemos simplesmente abrir cada PR e fazer os seus respectivos testes para a validação final.