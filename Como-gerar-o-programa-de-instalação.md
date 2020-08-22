**ATENÇÃO**: 
* O programa de instalação atual suporta apenas o sistema operacional Windows 10.
* Como ele requer o Java 11, nosso programa de instalação instalará também uma jre, para dispensar que na máquina do usuário final tenha uma jre previamente instalada.

Para simplificar a geração do instalador, e permitir que isso seja feito por qualquer um interessado, e também para reusar os arquivos de configuração gerados pelo Inno Setup e Launch4j, vamos todos ter o projeto da nossa solução clonado no _C:\\_, ou seja, assumimos que nossa solução esta no diretório _C:\my-git-usage-evidences_

Setup:
* Vamos precisar dos dois softwares abaixo. Instalei-os na sua máquina.
  *  [Inno Setup](https://jrsoftware.org/isinfo.php). Utilizamos a versão 6.0.5 (u). Este programa gera o programa de instalação, fazendo entre outras coisas a reunião de todos os arquivos necessário para usar a solução e colocando-os no sistema nos lugares esperados. Faz configuração no registro do sistema operacional também.
  *  [Launch4j](http://launch4j.sourceforge.net/). Utilizamos a versão 3.12. Ele transforma um jar em um executável. Com ele configuramos o executável a aceitar parametros de linha de comando. Com um executável, podemos configurar depois o executável a ser rodado co permissões de administraodr, etc.
* Precisamos também do fat-jar da nossa solução.
  * O fat-jar deve estar com a main class configurada para a classe _io.github.flauberjp.EvidenceGenerator_ no _pom.xml_. Geramos-o usando em sequência os maven lifecycles clean e package. Com isso o fat-jar é gerado em: _C:\my-git-usage-evidences\target\my-git-usage-evidences-jar-with-dependencies.jar_
* Precisamos criar um diretório jre no mesmo diretório onde localiza-se do .jar (_C:\my-git-usage-evidences\target_) para dentro da qual copiamos as pastas bin e lib de uma jre oficial. Isso é usado pelo programa Launch4j.
  * Garanta que exista uma pasta chamada _C:\my-git-usage-evidences\extras\Input\jre_ e que dentro dela exista uma subpasta também chamada jre e cujo conteúdo são pastas bin e lib de uma jre oficial. Isso é usado pelo programa Inno Setup.


Passos:
1. Antes de qualquer coisa, vamos precisar do fat-jar atualizado. Espera-se que o fat-jar esteja no seguinte caminho: C:\my-git-usage-evidences\target\my-git-usage-evidences-jar-with-dependencies.jar. Para gera-lo use o maven, usando os lifecycles _clean_ e _package_. ATENÇÃO: confirme que a versão no POM.xml esta correta.
1. Execute o programa Launch4j
1. Usando o botão _Open configuration_, importe o arquivo de configuração dele localizado em: _C:\my-git-usage-evidences\extras\gerar_muge.exe.xml_. **ATENÇÃO**: Para saber como esse arquivo de configuração foi gerado, verifique em [Como gerar os executáveis usando o Launch4j](https://github.com/flauberjp/my-git-usage-evidences/wiki/Como-gerar-os-execut%C3%A1veis-usando-o-Launch4j)
1. Clique no botão _Build wrapper_, o que gera o executável da nossa solução em _C:\my-git-usage-evidences\extras\output\mgue.exe_
1. Pode fechar o programa Launch4j
1. Execute o programa Inno Setup
1. Se a tela de Welcome aparecer, pode clicar no botão _Cancel_
1. Clique no botão _Open_ e escolha o script de instalação localizado em: _C:\my-git-usage-evidences\extras\Script gerador do programa de instalação.iss_. **ATENÇÃO**: Para saber como esse script foi gerado, verifique em [Como gerar o programa de instalação dos executáveis usando o Inno Setup](https://github.com/flauberjp/my-git-usage-evidences/wiki/Como-gerar-o-programa-de-instala%C3%A7%C3%A3o-dos-execut%C3%A1veis-usando-o-Inno-Setup)
1. Clique no menu Build -> Compile para gerar o instalador, o que gera o instalador da nossa solução em _C:\my-git-usage-evidences\extras\output\my-git-usage-evidences-inst-win64.exe_. Esse instalador pode ser distribuído pelos os usuários da nossa solução.