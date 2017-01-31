**Ao iniciar o desenvolvimento de qualquer funcionalidade, deve ser seguido o seguinte fluxo:**

1. Criar uma issue no github relacionando a uma estória no Pivotal;
2. Criar um branch (release|hotfix)-* para armazenar todo o desenvolvimento;
3. Marcar versão do projeto no arquivo package.json com commit. Ex.: `git commit -m "Bumped version number to v0.1.1"`
4. Abrir um PR que contém o passo-a-passo para testar a funcionalidade em staging; Lembre de especificar o PR da sua branch para o master;
5. Garantir que as nova versão tenha claro qual o valor agregado;

**O deploy é feito:**

* para staging quando o nome do branch começa com "release-*" ou "hotfix-*". Ex.: "release-v0.2.0" ou "hotfix-v0.1.4";
* para produção quando for criado uma tag e seu nome seguir o padrão [semver.org](http://semver.org);

**Referência:**

* [http://nvie.com/posts/a-successful-git-branching-model/](http://nvie.com/posts/a-successful-git-branching-model/)
* [https://trunkbaseddevelopment.com/5-min-overview/](https://trunkbaseddevelopment.com/5-min-overview/)