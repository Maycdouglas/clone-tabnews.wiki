# Escolhas iniciais
***
Sistema de Gerenciamento de Banco de Dados: Postgres
Query (Consultar): `pg (node-postgres)`
* `ORM (Object-Relational Mapping)` são muito utilizados, pois simplificam a utilização do SQL. Também abstrai a conexão com os diferentes tipos de banco de dados.
  - `Sequelize` é um exemplo de ORM
* Para esse projeto, vamos usar criar query de forma manual, fortificando o conhecimento em SQL.
Migrations (Migrações): `node-pg-migrate`
* Garante que o banco de dados tenha a mesma estrutura em qualquer máquina, pois seu esquema é gerado através de código.

# Docker
***
* `docker --version` - informa a versão instalada do docker
* `docker-compose --version` - informa a versão instalada do docker compose
  - essa forma será descontinuada e substituída por `docker compose`
* Deve criar, na raiz do projeto, um arquivo chamado `compose.yaml`. Nele será configurado o container do docker
  - Este arquivo deve contar com a imagem. A imagem é como se fosse um **arquivo .EXE** que será executado pelo container de acordo com as configurações feitas no **Docker File**.
  - Existem repositórios de imagem, como por exemplo o **Docker Hub**.
  - A versão **Alpine** do postgres utiliza o **Alpine Linux**, uma versão projetada para ocupar a menor quantidade de recursos possível.
  - No `compose.yaml`, coloque a imagem que deseja. Essa informação deve estar dentro de `database` que estará dentro de `services`, seguindo a identação.
  - Utilize o comando `docker compose up` para rodar o container. Entretanto, só rodará se tiver a variável de ambiente da senha definida.
  - No `compose.yaml`, coloque a chave `environment` dentro da chave `database` e dentro dela uma chave chamada `POSTGRES_PASSWORD` e declare a senha que desejar.
    - Nesse caso, declaramos a senha `"local_password"`
  - No `compose.yaml`, coloque a chave `ports` dentro da chave `database` e utilize `"-"` para listar as portas.
  - O formato é `host:guest`
  - No nosso caso, foi utilizado `5432:5432`
* `docker ps` - mostra os container que estão rodando.
* `docker ps -a` ou `docker ps -all` - lista todos os containers
* `docker logs [insira aqui o nome do container]` - retorna os logs daquele container
* `docker compose up --detach` ou `docker compose up -d` - sobe o container desanexado do terminal, rodando o serviço de banco de dados em background
* `sudo apt upgrade` - atualiza a lista dos pacotes do gerenciador de pacotes
* `sudo apt install postgresql-client` - instala apenas o client do postgres.
  - Pressione **Y** quando for perguntado
* `docker compose up -d --force-recreat` - recria o container
* `psql --host=localhost --username=postgres --port=5432` - cria um link entre o mundo externo e o mundo interno
  - será necessário digitar a senha definida anteriormente
  - rode um comando SQL para testar, como por exemplo `SELECT 1 + 1;`
* Mova o arquivo compose.yaml para a pasta infra.
  - será necessário informar isso no comando de subir o container, assim:
    - `docker compose --file infra/compose.yaml up` ou `docker compose -f infra/compose.yaml up`