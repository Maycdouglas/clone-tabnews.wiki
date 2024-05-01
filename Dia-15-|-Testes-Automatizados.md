***
# Instalação do Test Runner
***
Existem algumas opções no mercado, são elas: Mocha (Testes executados de forma serial), AVA (Testes executados de forma concorrente/paralela), playwright (Testes end-to-end) simulando até mesmo as interfaces e o Jest, que será o utilizado, devido sua facilidade de uso.
1. Execute em seu terminal: `npm install --save-dev jest@29.6.2`
2. No `package.json`, insira o seguinte script: `"test": "jest"` , comando responsável por todar os testes presentes no projeto.
3. Ainda no `package.json`, insira o seguinte script: `"test:watch": "jest --watch"` , comando responsável por deixar o Jest ligado enquanto altera o código, permitindo que testes sejam executados automaticamente a cada nova mudança.
***
# Criando Testes
***
1. Crie uma pasta chamada `tests` na raiz do projeto, para armazenar os testes criados.
2. Crie um arquivo com o seguinte padrão: `exemplo.test.js`
3. Dentro do arquivo, utilize a função `test` para criar seu teste. O primeiro argumento é uma string que representa o "nome" do teste e a segunda é uma callback function, na qual você escreverá o roteiro do teste.
4. Dentro da callback function, será necessário utilizar o `expect` da seguinte forma: `expect("exemplo").toBe("exemplo")`
