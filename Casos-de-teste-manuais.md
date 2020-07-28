Casos de teste: Projetos do Github não são listados
----------------------------------
Pré-requisito:
1. Git instalado localmente;
2. Projeto my-git-usage-evidences instalado.

Passos:
1. Crie um diretório qualquer, por exemplo, c:\tmp999
2. Clone um projeto qq do Github dentro da pasta c:\tmp999. Diretório do projeto clonado: c:\tmp999\rest-assured.
Use este comando: git clone https://github.com/rest-assured/rest-assured.git
3. Execute o programa my-git-usage-evidences, daí clique no botão "Selecionar a Pasta Pai dos Projetos Git para análise" e selecione a pasta c:\tmp999

Resultado:
- Uma analise será realizada, e no final nenhuma pasta deve ser listada em "Projetos Git detectados"

Casos de teste: Hook é gerado em um projeto Git
----------------------------------
Pré-requisito:
1. Git instalado localmente;
2. Projeto my-git-usage-evidences instalado.

Passos:
1. Crie um diretório qualquer, por exemplo, c:\tmp999
2. Crie um diretório com um arquivo com qualquer conteúdo, por exemplo, c:\tmp999\projetoTemp. O arquivo pode ser output.txt, insira uma string qualquer dentro dele
3. Acesse a pasta c:\tmp999\projetoTemp e digite o comando "git init", o que criará a pasta c:\tmp999\projetoTemp\.git
4. Execute o programa my-git-usage-evidences, daí clique no botão "Selecionar a Pasta Pai dos Projetos Git para análise" e selecione a pasta c:\tmp999
5. Em "Projetos Git detectados:", marque o projeto Git "c:\tmp999\projetoTemp"
6. Clique o botão "Aplicar configurações"

Resultado:
- Uma janela indicando que as configurações foram aplicadas é exibida. Na pasta "c:\tmp999\projetoTemp\.git\hooks" foi criado um arquivo chamado "pre-commit"


Casos de teste: Hook original existente não requer intervenção manual
----------------------------------
Pré-requisito:
1. Git instalado localmente;
2. Projeto my-git-usage-evidences instalado.

Passos:
1. Crie um diretório qualquer, por exemplo, c:\tmp999
2. Crie um diretório com um arquivo com qualquer conteúdo, por exemplo, c:\tmp999\projetoTemp. O arquivo pode ser output.txt, insira uma string qualquer dentro dele
3. Acesse a pasta c:\tmp999\projetoTemp e digite o comando "git init", o que criará a pasta c:\tmp999\projetoTemp\.git
4. Execute o programa my-git-usage-evidences, daí clique no botão "Selecionar a Pasta Pai dos Projetos Git para análise" e selecione a pasta c:\tmp999
5. Em "Projetos Git detectados:", marque o projeto Git "c:\tmp999\projetoTemp"
6. Clique o botão "Aplicar configurações"

Resultado:
- Uma janela indicando que as configurações foram aplicadas é exibida. Na pasta "c:\tmp999\projetoTemp\.git\hooks" foi criado um arquivo chamado "pre-commit"
