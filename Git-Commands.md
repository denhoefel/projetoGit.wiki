git init -> Inicia o git

Git add readme.md-> manda arquivos para STAGING
precisa informar o arquivo que quer incluir

Git status -> verificar o status do que está acontecendo

Git commit -m "primeiro commit"

git branch -m "main" -> para trocar a nomenclatura de Master para Main

git remote add origin https://github.com/denhoefel/projetoGit.git -> para vincular o git da máquina com o github. Isso é usado só na primeira vez.
Agora precisamos mandar os arquivos.

git push -u origin main -> para mandar os arquivos para o repositório


Atualizar novos arquivos.
Depois de atualizar os arquivos no PC você faz:
git add . -> para adicionar todos
git commit -m "nome da mudança"
git push origin  main
