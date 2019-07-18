1. Verificar útima tag no github gerada no padrão de tag (https://semver.org/)
2. Checar se a `develop`e `master` local estão batendo com a versão na origin
3. Criar branch de release com nome da tag
4. Revisar alterações no PR gerado
5. Merge local PR de release com a `master` 
6. Gerar tags apartir da `master`
7. Atualizar imagens da lista do webservice no cluster do `Bonde Production`
8. Abra os serviços listados em abas
9. Edite a imagem com o nome da versão gerada
10. Atualiza o serviço com a imagem dando Upgrade
11. Verificar se todos os containers no webservice foram atualizados
12. Entrar numa mobilização verificar scripts que são carregados
13. Testar todas as features que entraram na release

