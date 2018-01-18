## Conceitos obrigatórios

* https://github.com/dvajs/dva/blob/master/docs/Concepts.md
* Todas as bibliotecas devem ser traduzidas, recomendamos o uso do react-intl
* Depender o mínimo possível de bibliotecas externas
* Manter versionamento de dependências externas fixado, para realização de upgrade manual

## Padronização da estrutura de pasta dependendo do tipo de package

- application (docker image)
- libraries redux
- libraries pure

## Separação dos módulos para o ecosistema

applications
- bonde-admin
- bonde-public

libraries redux
- bonde-webpage (ex-webviewer)

libraries pure
- bonde-webpage-donation
- bonde-webpage-pressure
- bonde-webpage-form
- bonde-webpage-content