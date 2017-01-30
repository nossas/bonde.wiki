Ao iniciar o desenvolvimento de qualquer funcionalidade, deve ser seguido o seguinte fluxo:

1. Criar uma issue no github relacionando a uma estória no Pivotal;
2. Criar um branch (feature|fix)-* para armazenar todo o desenvolvimento;
3. Abrir um PR que contém o passo-a-passo para testar a funcionalidade em staging;
- Talvez isso não deva ser um PR, ou se for um PR tem que especificar que vai abrir para a branch (hotfix|release)-*
4. Garantir que as novas mudanças propostas não gerem novos bugs
- Não é uma instrução concreta, precisa gerar um valor mensurável
5. Ao aceitar o PR para o master, deve ser gerado apenas um commit

O deploy é feito:

* para staging quando o nome do branch começa com "release-*" ou "hotfix-*". Ex.: "release-v0.2.0" ou "hotfix-v0.1.4";
* para produção quando for criado uma tag e seu nome seguir o padrão [semver.org](https://semver.org);