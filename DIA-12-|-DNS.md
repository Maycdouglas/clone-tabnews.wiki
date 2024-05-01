# Alteração do Servidor Autoritativo

Vamos alterar o servidor autoritativo, que inicialmente é da dominio.com.br para o da Vercel.

Uma vez com o domínio comprado, basta acessar a Vercel (ou outra plataforma que ofereça o serviço necessário) e registrar seu domínio lá. Após isso, deve configurar o DNS o

1. Acesse sua conta da Vercel e cique em Domains
2. Clique no botão Add para adicionar um novo domínio
3. Selecione o projeto que deseja vincular ao domínio
4. Insira o domínio
5. Clique na opção Nameservers e depois em Enable Vercel DNS
6. Copie o conteúdo de Intended Nameservers
7. Acesse o site do registrador escolhido (nosso caso é o dominio.com.br)
8. Vá em Alterar Servidores DNS e cole os itens copiados.
9. Aguarde algumas horas para as mudanças serem confirmadas.

Links importantes:
* [whatsmydns.net](https://www.whatsmydns.net/)