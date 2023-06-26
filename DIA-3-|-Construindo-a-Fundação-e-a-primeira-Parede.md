***
# Construindo a Fundação
***
Para construir a fundação, é importante definir a versão do Node.js que será utilizada no projeto e garantir que essa versão seja instalada na máquina de quem for executar o código no futuro. Para isso, abaixo estão os comandos utilizados e função de cada um deles.

**OBS:** O último comando é muito importante, pois define a versão em que o ambiente de trabalho será inicializado toda vez. Sem este comando, uma versão alternativa pode acabar sendo utilizada após a reinicialização.

* `run "nvm ls"` - lista as versões do NODE disponíveis
* `copy hydrogen version` - versão escolhida na aula para ser utilizada no projeto
* `run "nvm install lts/hydrogen"` - instala a versão escolhida
* `create .nvmrc file manually` - criação do arquivo responsável por guardar as instruções de inicialização do projeto
* `add "lts/hydrogen" in first line and break next one` - não esquecer de deixar a última linha do arquivo vazia
* `run "nvm alias default lts/hydrogen"` - altera a versão do node.js que será inicializada ao entrar no ambiente de trabalho

Abaixo algumas anotações importantes:
* `nvm` = Node Version Manager
* `lts` = Long Term Support - Suporte de Longo Prazo
  * Significa que tal módulo terá suporte por bastante tempo ainda``
* `rc` presente no final de nomes de alguns arquivos significa <kbd>Run Commands</kbd>.
  * Nestes arquivos estão presentes instruções de inicialização do projeto.
  * Com o comando nvm install, o script é executado e instala-se o que foi mencionado no arquivo

***
# Construindo a primeira Parede
***