# CURL
***
Comandos CURL para visualizar a comunicação entre o navegador e o servidor:
* `curl http://localhost:3000/api/status`
* > o endereço deve ser alterado de acordo com o projeto, obviamente
* `curl http://localhost:3000/api/status --verbose`

No retorno, temos três tipos de informações:
* As linhas que iniciam com `*`
  * Informam o que o CURL está fazendo internamente
* As linhas que iniciam com `>`
  * Mostra o que foi enviado para o servidor, a `request`
* As linhas que iniciam com `<`
  * Mostra o que o servidor enviou de volta, a `response`
***
# API
Uma API tende a mudar bem menos do que uma interface web. Suas mudanças são divididas em dois grandes grupos:
* Breaking Changes
  * São mudanças que quebram os scripts que se integraram na API. Por exemplo, alteração do nome das chaves ou exclusão de uma chave ou alteração no tipo do dado retornado.
* Non-breaking Changes
  * São mudanças que não quebram os scripts integrados. Por exemplo, adição de uma nova chave.

* top level bullet one
  * sub-bullet  
    * sub-bullet 2 