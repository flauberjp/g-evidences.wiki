Como gerar e usar o programa que registra o uso do git

Para gerar o fat-jar, escolha o _Maven Lifecycle_ **package**, como indicado na imagem abaixo.
![](https://github.com/flauberjp/my-git-usage-evidences/blob/media/media/maven-lifecycle-para-gerar-jar.jpeg)

O fat-jar é gerado dentro da pasta _target_, na imagem abaixo ele é o arquivo _contributions-cal-1.0-SNAPSHOT-jar-with-dependencies_.
![](https://github.com/flauberjp/my-git-usage-evidences/blob/media/media/path-do-jar-gerado.jpeg)

Para o programa ser efetivo, inclua-o na pasta .git/hooks do projeto no qual você quer que seu uso do git seja registrado, na imagem abaixo o fat-jar foi incluido na pasta rails-demo-postgres/.git/hooks. rails-demo-postgres é um projeto versionado usando o git, já que o fato dele possuir uma pasta oculta .git evidencia isso.
![](https://github.com/flauberjp/my-git-usage-evidences/blob/media/media/local-do-hook-onde-vai-o-script-e-o-jar.jpeg)

O diretório hooks contém uma série de scripts que são executados em função do uso do git pelo usuario, existem vários por padrão, mas com a extensão .sample eles não são executados por padrão. Para ter o nosso fat-jar executado, renomei o arquivo pre-push.sample para pre-push, e edite seu conteúdo de maneira que ele contenha o conteúdo exibido na imagem abaixo.
![](https://github.com/flauberjp/my-git-usage-evidences/blob/media/media/conteudo-do-script.jpeg)

Finalmente para ele funcionar, basta executar o comando git push no seu projeto, no caso deste exemplo, no projeto rails-demo-postgres, e confirmar que no seu projeto my-git-usage-evidences um push foi registrado. 