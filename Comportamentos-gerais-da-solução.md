O processo de instalação
====================
1. Acessar a URL do projeto na Internet
2. Selecionar link para baixar a solução (programa de instalação da nossa solução)
3. Executar o programa de instalação, onde uma tela 
será exibida para o usuário com opções
3.1. Opção 1: diretório de instalação, por padrão será  C:\Arquivo de Programas\my-git-usage-evidences, para onde os arquivos do programa serão copiados
3.2. Opção 2: Botão "Iniciar instalação"
4. Ao iniciar a instalação, uma barra de progresso deverá ser exibida refletindo o percentual de avanço da instalação, onde quando concluído será exibido um checkbox "Iniciar aplicação ao fechar" e um botão "Fechar", que encerrará a aplicação. Se o checkbox tiver sido marcado, a aplicação deverá ser iniciada automaticamente.
5. O processo de instalação fará o seguinte:
5.1. Criar pasta my-git-usage-evidences dentro do menu Inicial do Windows
5.2. Criar um link chamado "my-git-usage-evidences" que iniciará de fato a nossa solução
5.3. Criar um link "Uninstall" que desfazerá o que foi feito no processo de instalação

A execução do programa
=====================
1. Ao executar o programa, será exibido uma tela solicitando informações suficientes para o programa acessar o github do usuário, incluindo o nome do projeto onde as evidencias de uso do git serão registrads, cujo valor sugerido será 'my-git-usage-evidences'
2. O acesso ao github passado será validado antes de prosseguir.
2.1. Ao se conseguir acesso, já criar um repo com o nome do projeto onde as evidencias de uso do git serão registradas
2.2. Esse projeto conterá um arquivo README.md e um arquivo index.html. O arquivo index.html será usado para registrar as evidências do uso do git
3. Será exibido ao usuário uma lista de projetos detectados como 'projetos git' onde ele selecionará os que terão o uso do git neles evidenciados por esta solução
4. O programa terá um botão 'Configurar projetos Git', que ao ser clicado, o seguinte processamento será realizado:
4.1. Para cada projeto Git selecionado criar um pre-push hook (um modelo baseado no hook .git\hooks\pre-push.sample) na pasta .git\hooks\ para que ele faça uma chamada a nossa solução, por exemplo, ele terá o seguinte conteúdo:
* Nome do arquivo: pre-push
* Local do arquivo no projeto que esta sendo modificado: .git\hooks\
* Conteúdo: 
#!/bin/sh
java -jar C:/Progra~1/my-git-usage-evidences/my-git-usage-evidences.jar 
exit 0

