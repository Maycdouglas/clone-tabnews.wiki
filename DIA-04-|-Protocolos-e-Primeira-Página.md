***
# Protocolos
***
Existem vários tipos de protocolos, alguns deles são:
* **HTTP (Hypertext Transfer Protocol)**: Um protocolo que define regras para transferência de documentos que possuem referência no hypertext
* **FTP (File Transfer Protocol)**: Protocolo dedicado para transferência de arquivos.
* **SMTP (Simple Mail Transfer Protocol)**: Protocolo utilizado para transferência de mensagens de e-mail

Um protrocolo é um acordo/padrão que segue regras conhecidas entre as duas partes que estão tentando se comunicar. Ou seja, ele define onde começar, por onde será dada e onde termina essa comunicação entre as partes.

***
# Subindo a Primeira Página
***

Com a dependência `Next` instalada, podemos levantar o servidor, utilizando o comando `next dev`. Porém, ao rodar o comando, só dará certo se instalar o `Next` de forma global. Para rodar com o `Next` instalado de forma local, é necessário que o seguinte procedimento seja feito:

Acesse o `package.json` e vá em `scripts`. Lá, preencha da seguinte forma: `"dev": "next dev"`. Agora para levantar o servidor, basta utilizar o comando `npm run dev`.


O Next utiliza o sistema **File-Based Routing (Roteamento Baseado em Arquivos)**. Ou seja, o Next irá procurar em seu diretório (`pages` ou `app`) por um arquivo `.js` com o nome da rota mencionada na URL, por exemplo:

**URL = www.site.com/produtos**

**Arquivo: produtos.js**

Outra forma de isso acontecer é através do nome da pasta. Basta ter um arquivo `index.js` dentro dela, veja:

**pages > produtos > index.js**

**URL = www.site.com/produtos**

**OBS:** Caso exista um `index.js` dentro da pasta `pages`, esta será a `Home` do site.

Colocando a mão na massa, criamos a pasta `pages` no nosso diretório principal e dentro dela foi criado um arquivo chamado `index.js`
Neste arquivo, criamos um componente que retornaria um um elemento textual do HTML escrito `"Hello World"`.
Assim, foi possível levantar o servidor sem apresentar mensagem de erro na tela (o que acontecia antes, por não conseguir encontrar um arquivo)
