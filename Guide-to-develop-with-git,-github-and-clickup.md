# Seja bem vindo ao guia de utilização das ferramentas Git, GitHub e Clickup..!

Este guia inicia a partir dos cards já definidos no ClickUp para cada sprint.

## 1 - ClickUp

* Para cada card do clickup relacionado ao desenvolvimento de software, este guia deverá ser seguido.

1. Ao iniciar nova atividade, mover card do click up para "Em progresso";
![clickup_1](https://user-images.githubusercontent.com/74792203/137919237-0beaefb6-8d53-402d-8b52-5e40e291ba45.jpg)
2. Abrir janela do card e copiar seu "Task ID";
![clickup_2](https://user-images.githubusercontent.com/74792203/137919792-f5f9aed5-01eb-423a-b842-d9b8aafe05d5.jpg)

## 2 - Git

3. Abrir janela do Git Bash dentro do diretório do projeto (garantir que ao iniciar nova atividade a branch a ser usada seja a dev);               
![git_1](https://user-images.githubusercontent.com/74792203/137923489-c554973d-6bb8-48bd-a2db-f53a035d5472.jpg)

4. Rodar o comando "git fetch --all" para atualizar sua árvore de commits e branchs de acordo com o GitHub; 
![git_6](https://user-images.githubusercontent.com/74792203/137930085-4cdf1015-a9a2-4149-8702-9cd855f3a634.jpg)

5. Rodar o comando "gitk --all" para termos uma visualização da árvore de commits;
![git_3](https://user-images.githubusercontent.com/74792203/137930714-ad6bbea9-8729-4456-a436-2df19dd4d141.jpg)

6. Também garantir que a branch dev local esteja no mesmo ponto que a branch dev do GitHub (remotes/origin/dev);
![git_2](https://user-images.githubusercontent.com/74792203/137922099-266845ab-7870-440d-9c7c-1fc95d11f8b1.jpg)

7. Caso a branch dev local não esteja no mesmo ponto da branch dev do GitHub, caso contrário pular para o ítem 10. 
8. Selecionar **o commit** da branch dev do servidor e clicar com o botão direito do mouse, selecionando a opção "Create New Branch";              
![git_4](https://user-images.githubusercontent.com/74792203/137925180-f3df3ff4-9184-4bb5-9e9f-a42920fe88ec.jpg)

9. Digitar o nome "**dev**", clicar em "**Create**" e confirmar o "**Overwrite**" da branch dev antiga conforme mostra figura a seguir;                 
![git_5](https://user-images.githubusercontent.com/74792203/137927932-a91234dc-7e86-46ea-a0ab-8e004d7c4d5f.jpg)
* Lembrar que caso você esteja na branch dev local, deverá fazer o chekout para qualquer outra branch para que o "Overwrite" funcione. Logo após o "Overwrite" deverá retornar para branch dev local. O checkout entre as branches pode ser executado clicando-se sobre o nome da branch com o botão direito do mouse e selecionando a opção "Check out this branch", conforme a imagem a seguir:                           
![git_7](https://user-images.githubusercontent.com/74792203/137931704-afb34695-bf2b-464f-bd4f-6b10de4daa03.jpg)
* Outro detalhe importante é que você deverá ter todas as suas alterações comitadas antes de fazer o check out entre as branches;

10. Com a branch dev (local) no mesmo ponto da branch dev (servidor GitHub), podemos criar a branch referente à nova atividade a ser executada. Selecionar **o commit** da branch dev local e clicar com o botão direito do mouse, selecionando a opção "**Create New Branch**";
![git_8](https://user-images.githubusercontent.com/74792203/137933612-115ce53f-656f-40e5-95b3-18e770cb86c7.jpg)

11. Neste ponto vamos colar o **Task ID** do Click Up, que copiamos anteriormente e clicar em "**Create**". Conforme mostra a figura a seguir:              
![git_9](https://user-images.githubusercontent.com/74792203/137934196-867cf16c-b2bf-4fdd-967e-0d196aae30d4.jpg)

12. Uma vez criado o branch da nova atividade deveremos fazer o Check Out dessa branch, para que as alterações sejam realizadas nela;
![git_10](https://user-images.githubusercontent.com/74792203/137935163-3ac0174b-b4f8-49f6-9322-59b2b3411072.jpg)

13. Feito o check out na nova branch a árvore de commits deverá ficar como mostra a figura a seguir (Com a nova branch em negrito no mesmo ponto da branch dev):
![git_11](https://user-images.githubusercontent.com/74792203/137935859-d59a228a-77dd-47b6-87fe-aa58080af866.jpg)