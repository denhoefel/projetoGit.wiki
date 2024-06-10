## Trocar a nomenclature de Master para Main
* git branch -m "main"

## Criação do projeto e primeira adição no gitub

1. git init -> Inicializar um repositório
1. git add <arquivo> -> Adicionar arquivos ao Staging 
1. git commit -m "mensagem do commit" -> para colocar no repositório local
1. git remote add origin https://github.com/denhoefel/projetoGit.git -> Adicionar um repositório remoto ao seu repositório Git local: 
1. git push -u origin main -> para mandar os arquivos para o github. Usando o -u origin main vai possibilitar que nas próximas vezes já se saiba a branch a ser atualizada.


## Atualizar arquivos do projeto
Após atualizar os arquivos no PC você faz:
1. git add . -> para adicionar todos ao staging
1. git commit -m "nome da mudança" -> para colocar no repositório local
1. git push origin  main -> para mandar os arquivos para o github


## Criação de uma Branch para trabalhar em alguma outra coisa
Antes de fazer as modificações, você precisa criar a branch.
1. git checkout -b "nova-branch" -> vai ser aberto a nova branch criada.
Agora, pode atualizar os arquivos no editor.
1. git add . -> para adicionar todos ao staging
1. git commit -m "nome da mudança" -> para colocar no repositório local
1. git push origin  **nova-branch**-> para mandar os arquivos para a nova branch


## Fazer Merge de uma Branch para outra
Acessa a main
1. git checkout main
1. git merge nova-branch
1. git push origin main

### Pegar código do Github e mandar para PC
1. Vá na pagina do repositório e encontre o link dele no botão "Código"
1. Crie uma pasta no PC e acesse pelo Git Bash
1. Comando git clone + URL

### Principais Conceitos do Git
* Repositório (Repository): Um repositório Git é um local onde o histórico completo de um projeto é armazenado. Pode ser local (no seu computador) ou remoto (hospedado em serviços como GitHub).
* Commit: Um commit é uma "fotografia" do estado atual do projeto. Ele registra as mudanças feitas nos arquivos e é identificado por um hash SHA-1 exclusivo.
* Branch: Uma branch é uma ramificação do projeto principal. Permite que os desenvolvedores trabalhem em diferentes funcionalidades ou correções de bugs de forma isolada.
* Merge: O processo de merge combina as alterações de diferentes branches em uma única branch.
* Clone: Clonar um repositório significa copiar todo o histórico do projeto para o seu computador.
* Pull: O comando pull é usado para buscar e integrar (merge) alterações do repositório remoto para o repositório local.
* Push: O comando push é usado para enviar suas mudanças locais para o repositório remoto.
* Staging Area: Área de preparação onde as mudanças são colocadas antes de serem commitadas.
* .gitignore: Arquivo usado para especificar quais arquivos ou diretórios devem ser ignorados pelo Git.

### Workflow Básico do Git
1. Inicializar um repositório: git init
1. Adicionar arquivos à área de preparação: git add <arquivo>
1. Fazer um commit: git commit -m "mensagem do commit"
1. Clonar um repositório existente: git clone <url do repositório>
1. Criar uma nova branch: git checkout -b <nome da branch>
1. Fazer merge de uma branch: git merge <nome da branch>
1. Enviar mudanças para um repositório remoto: git push
1. Buscar mudanças de um repositório remoto: git pull

![image](https://www.devopsschool.com/blog/wp-content/uploads/2023/09/image-222.png)

