***
# Estágios do arquivo
***
* **MODIFIED** -> Quando um arquivo já registrado no repositório sofre alguma alteração.
* **STAGED** -> Quando um arquivo está "em cima do palco", pronto para ser registrado no repositório.
* **COMMITTED** -> Quando o arquivo é registrado no repositório.
* **UNTRACKED** -> Arquivo que ainda não foi rastreado pelo git, ou seja, um arquivo novo.
***
# Comandos
***
* `git log` -> mostra os commits registrados no repositório
* `git status` -> compara os arquivos atuais do repositório com os arquivos presentes no último commit realizado
* `git add .gitignore` -> Coloca o arquivo no estágio STAGED
* `git commit -m "insira uma mensagem aqui"` -> Coloca os arquivos que estavam no estágio STAGED no estágio COMMITED, registrando o commit no repositório
* `git diff` -> mostra as diferenças entre o último commit e o repositório atual
* `git commit --amend` -> emenda as alterações atuais com o commit anterior
* `git push` -> Empurra os arquivos locais para o repositório online
* `git push -f` ou `git push --force` -> Força o empurrão dos arquivos locais para o repositório online
* `git pull` -> Puxa os arquivos online para o repositório local



***
# Git Ignore
É um arquivo que permite que outros arquivos sejam ignorados pelo git no momento de realizar um commit. O arquivo deve ser chamado de `.gitignore`


