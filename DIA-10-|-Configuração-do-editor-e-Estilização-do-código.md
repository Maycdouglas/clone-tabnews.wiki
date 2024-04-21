***
# Configuração do Editor
***
Será necessário ativar a sincronização do editor, por estarmos utilizando o Visual Studo Code através do Codespaces. Para isso, clique no ícone de perfil e depois na opção de sincronização. Pode ser solicitado que faça Login novamente. Essa ativação vai permitir que extensões sejam devidamente instaladas quando uma instância do Codespaces for resetada.

## Outras configurações
* Acesse Settings do VS CODE e busque `formatter`. Selecione a opção `Prettier` na seção `Editor: Default Formatter`
* Busque `format on save` e ative a opção
* Busque `auto save` e desabilite essa opção

## EditorConfig
Essa ferramenta permite que todos os colaboradores utilizem automaticamente as mesmas configurações de editor, como por exemplo o tamanho de uma identação. Vale lembrar que ela atua ANTES de salvar um arquivo. Alguns editores já vem com ela instalada, em outros é necessária uma instalação de Extensão, como é o caso do VS CODE.
* Crie um arquivo `.editorconfig` na pasta do projeto e escreva `root = true`, assim será definida a raiz do editorconfig, pois é possível criar novos arquivos em outras pastas para utilizar configurações isoladas.
* Insira no `.editorconfig`: `[*]` para que todas as configurações abaixo dele sejam aplicadas a todos os arquivos.
* Insira no `.editorconfig`: `indent_style = space` para definir o que será consideração na indentação e `indent_size = 2` para definir o tamanho.

***
# Estilização do código
***
Para manter uma padronização do código, usaremos o Prettier.
* Execute o comando `npm install prettier -D`. O `-D` é para indicar que ele deve ser salvo como uma dependência somente de desenvolvimento.
* Também tive que rodar o `npm audit fix`, conforme o Terminal me indicou, pois apresentou 2 vulnerabilidades.
* No `package.json`, insira o seguinte script: `"lint:check": "prettier --check ."` para rodar o modo de conferência em todos os diretórios.
* No `package.json`, insira o seguinte script: `"lint:fix": "prettier --write ."` para rodar o modo de escrita em todos os diretórios.
* Para rodar esses comandos automaticamente, basta instalar a extensão do VS Code chamada Prettier e seguir as configurações de editor mencionadas anteriormente.
