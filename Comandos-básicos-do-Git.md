Caso você prefira usar o git por linha de comando, sem uma interface, poderemos utilizar os seguintes comandos:

## git clone
Com o comando git clone você clona um repositório para sua máquina. Uso: `git clone [url]`.                                                     
Por exemplo, caso você queria clonar o repositório deste projeto, você pode fazê-lo da seguinte forma: `git clone git@github.com:lactec-gs/dev-guide.git`

## git add 
O comando git add pode ser usado para adicionar arquivos ao índice. Por exemplo, o seguinte comando irá adicionar um arquivo chamado temp.txt presente no diretório local para o índice:
Uso: `git add temp.txt`

## git commit
O comando git commit é usado para confirmar as alterações na cabeça. Tenha em atenção que quaisquer alterações efetuadas não irão para o repositório remoto com esse comando. Uso: 
`git commit –m “coloque sua mensagem aqui”`

## git status
O comando git status exibe a lista de arquivos alterados juntamente com os arquivos que ainda não foram adicionados ou confirmados. Uso: `git status`

## git push 
O comando git push é outro dos comandos git básicos mais usados. Uma simples execução envia as alterações feitas para o ramo desejado do repositório remoto associado ao diretório de trabalho. Uso: `git push origin <nome_da_branch>`

## git checkout
O comando git checkout pode ser usado para criar branches ou alternar entre elas.                                                                        
Por exemplo, o seguinte comando cria uma nova branch e muda para ela: `git checkout -b <branch-name>`                                                                                                               
Para simplesmente mudar de uma branch para outra, use: `git checkout <branch-name>`

## git branch
O comando git branch pode ser usado para listar, criar ou excluir branches.                                                                                 
Para listar todas as branches presentes no repositório, use: `git branch`                                                                               
Para excluir um ramo, use: `git branch –d <branch-name>`

## git pull
Para mesclar todas as alterações presentes no repositório remoto para o diretório de trabalho local, o comando pull é usado. Uso: `git pull`

## git merge
O comando git merge é usado para mesclar uma branch na branch ativa. Uso: `git merge <branch-name>`

## git rm
O comando git rm pode ser usado para remover arquivos do índice e do diretório de trabalho. Uso: `git rm filename.txt`

## git stash
Provavelmente um dos menos conhecidos comandos git básicos é o git stash, que ajuda a salvar as mudanças que não devem ser comitadas imediatamente, mas em uma base temporária. Um exemplo de utilização deste comando, é quando o desenvolvedor estiver no meio da atividade, e precisa realizar uma revisão de um código em outra branch. Primeiro ele executa o `git stash`, troca para a branch que precisa ser revisada, ao terminar a revisão volta para a branch da sua atividade e executa o `git stash pop`

## git fetch
O comando git fetch permite que um usuário obtenha todos os objetos do repositório remoto que atualmente não residem no diretório de trabalho local. Uso: `git fetch origin`