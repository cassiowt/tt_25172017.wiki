## Lista de dicas e procedimentos

`$ git init`  **Inicia um diretório Git**

`$ echo "primeira linha do arquivo" > exemplo.txt ` **criar um arquivo**

`$ git add .`  **Adiciona um arquivo ao Git**

`$ git commit -m "Primeiro commit" `**Realiza um commit, comentando** 

`$ git checkout -b dev`  **cria uma nova branch, chamada dev, fazendo o checkout para ela**

`$ echo "Segunda Linha" > exemplo.txt` **adiciona uma linha a um arquivo**_

`$ git commit -a -m "Segundo commit"` **Realiza um commit, comentando**

`$ git checkout master` **Realizamos um checkout a branch master, sem o segundo commit** 

## Voltando e alterando commits.

`$ git checkout HEAD~3 `**volta tres commit**

`$ echo "nova linha em novo arquivo" > novoarquivo.txt` **Cria novo arquivo em tres commits atraz**

`$ git commit -m"adicionado arquivo em commit anterior"` **Commita e comenta o novo arquivo**

`$ git checkout master` **voltamos ao branch master**


