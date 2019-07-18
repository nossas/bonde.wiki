1. Verificar útima tag no github gerada no padrão de tag semver.org
2. Checar se a `develop`e `master` se tá batendo com o origin
3. Criar branch de release com nome da tag
4. Revisar alterações no PR gerado
5. Merge local PR de release com a `master` 
6. Gerar tags apartir da `master`
7. Atualizar imagens dos webservices no cluster
8. Abra os serviços listados em aba
9. Edite a imagem com o nome da versão gerada
10. Atualiza o serviço com a imagem

