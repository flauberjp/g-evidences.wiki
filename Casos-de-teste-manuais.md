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
6. Clique o botão "Aplicar configurações", aguarde a janela indicando que as configurações foram aplicadas ser exibida. Acesse a pasta "c:\tmp999\projetoTemp\.git\hooks", uma cópia do arquivo "pre-commit" que foi criado será usada em um passo posterior
7. Novamente crie um diretório com um arquivo com qualquer conteúdo, por exemplo, c:\tmp999\projetoTemp2. O arquivo pode ser output.txt, insira uma string qualquer dentro dele
8. Acesse a pasta c:\tmp999\projetoTemp2 e digite o comando "git init", o que criará a pasta c:\tmp999\projetoTemp2\.git
9. Acesse novamente o my-git-usage-evidences (havia sido iniciado no paso 3.), daí clique novamente no botão "Selecionar a Pasta Pai dos Projetos Git para análise" e selecione a pasta c:\tmp999
10. Em "Projetos Git detectados:", marque também o projeto Git "c:\tmp999\projetoTemp2"
11. Copie o arquivo "pre-commit" do passo 6 para a pasta c:\tmp999\projetoTemp2\.git\hooks
12. Clique o botão "Aplicar configurações"

Resultado:
- Como o hook em c:\tmp999\projetoTemp2\.git\hooks\pre-commit é igual ao gerado pelo programa no passo 6, o programa aceitará nossa cópia sem sugerir intervenção manual

Casos de teste: Hook existente criado pelo usuário requer intervenção manual
----------------------------------
Pré-requisito:
1. Git instalado localmente;
2. Projeto my-git-usage-evidences instalado.

Passos:
1. Crie um diretório qualquer, por exemplo, c:\tmp999
2. Crie um diretório com um arquivo com qualquer conteúdo, por exemplo, c:\tmp999\projetoTemp. O arquivo pode ser output.txt, insira uma string qualquer dentro dele
3. Acesse a pasta c:\tmp999\projetoTemp e digite o comando "git init", o que criará a pasta c:\tmp999\projetoTemp\.git
4. Crie o arquivo c:\tmp999\projetoTemp\\.git\hooks\pre-commit com algum conteúdo aleatório
5. Execute o programa my-git-usage-evidences, daí clique no botão "Selecionar a Pasta Pai dos Projetos Git para análise" e selecione a pasta c:\tmp999
6. Como "c:\tmp999\projetoTemp" já contém o hook pre-commit, ele já estará marcado 
7. Clique o botão "Aplicar configurações", aguarde a janela indicando que as configurações foram aplicadas ser exibida. 

Resultado:
- Uma janela será exibida indicando que o projeto c:\tmp999\projetoTemp precisa de uma intervenção manual por parte do usuário, indicando a inserção de uma linha de comando no mesmo, indicada também na mensagem

Casos de teste: Projeto Git previamente configurado deve ter hook removido caso sua configuração seja desfeita e o hook tenha formato padrão
----------------------------------
A definir

Casos de teste: Projeto Git previamente configurado deve ter comando principal removido do hook customizado do usuário caso sua configuração seja desfeita
----------------------------------
A definir