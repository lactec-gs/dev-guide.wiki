# Desenvolvimento de nova atividade

Este guia inicia a partir dos cards já definidos no ClickUp para cada sprint.

## 1 - ClickUp

* Para cada card do clickup relacionado ao desenvolvimento de software, este guia deverá ser seguido.

1. Ao iniciar nova atividade, mover card do click up para "Em progresso";
![clickup_1](https://user-images.githubusercontent.com/74792203/138033440-fe9c00ab-6dc3-48e2-be7d-886d6c7aa361.jpg)
2. Abrir janela do card e copiar seu "Task ID";                                                                                                       
No momento da criação do card no ClickUp solicitar a cópia do **TASK ID** na descrição, caso não tenha acesso às funcionalidades do GitHub;
![clickup_2](https://user-images.githubusercontent.com/74792203/137919792-f5f9aed5-01eb-423a-b842-d9b8aafe05d5.jpg)

## 2 - Git

### Árvore de commits

3. Abrir janela do Git Bash dentro do diretório do projeto (garantir que ao iniciar nova atividade a branch a ser usada seja a dev);               
![git_1](https://user-images.githubusercontent.com/74792203/138033321-cf77c676-609c-4fa0-931a-05af0e3d4fb6.jpg)

4. Rodar o comando "git fetch --all" para atualizar sua árvore de commits e branchs de acordo com o GitHub; 
![git_6](https://user-images.githubusercontent.com/74792203/138033044-cdd6dac6-1859-45e2-9480-2e3edee1dedd.jpg)

5. Rodar o comando "gitk --all" para termos uma visualização da árvore de commits;
![git_3](https://user-images.githubusercontent.com/74792203/138033242-3156b97d-750b-4df7-8f28-fcf1a9a3b933.jpg)

6. Também garantir que a branch dev local esteja no mesmo ponto que a branch dev do GitHub (remotes/origin/dev);
![git_2](https://user-images.githubusercontent.com/74792203/137922099-266845ab-7870-440d-9c7c-1fc95d11f8b1.jpg)

### Atualizando a branch local dev

7. Caso a branch dev local não esteja no mesmo ponto da branch dev do GitHub executar os **passos 8 e 9**, caso contrário pular para o **passo 10**. 
8. Selecionar **o commit** da branch dev do servidor e clicar com o botão direito do mouse, selecionando a opção "Create New Branch";              
![git_4](https://user-images.githubusercontent.com/74792203/137925180-f3df3ff4-9184-4bb5-9e9f-a42920fe88ec.jpg)

9. Digitar o nome "**dev**", clicar em "**Create**" e confirmar o "**Overwrite**" da branch dev antiga conforme mostra figura a seguir;                 
![git_5](https://user-images.githubusercontent.com/74792203/137927932-a91234dc-7e86-46ea-a0ab-8e004d7c4d5f.jpg)
* Lembrar que caso você esteja na branch dev local, deverá fazer o chekout para qualquer outra branch para que o "Overwrite" funcione. Logo após o "Overwrite" deverá retornar para branch dev local. O checkout entre as branches pode ser executado clicando-se sobre o nome da branch com o botão direito do mouse e selecionando a opção "Check out this branch", conforme a imagem a seguir:                           
![git_7](https://user-images.githubusercontent.com/74792203/137931704-afb34695-bf2b-464f-bd4f-6b10de4daa03.jpg)
* Outro detalhe importante é que você deverá ter todas as suas alterações comitadas antes de fazer o check out entre as branches;

### Criação e Check Out da nova branch
10. Com a branch dev (local) no mesmo ponto da branch dev (servidor GitHub), podemos criar a branch referente à nova atividade a ser executada. Selecionar **o commit** da branch dev local e clicar com o botão direito do mouse, selecionando a opção "**Create New Branch**";
![git_8](https://user-images.githubusercontent.com/74792203/137933612-115ce53f-656f-40e5-95b3-18e770cb86c7.jpg)

11. Neste ponto vamos colar o **Task ID** do Click Up, que copiamos anteriormente e clicar em "**Create**". Conforme mostra a figura a seguir:              
![git_9](https://user-images.githubusercontent.com/74792203/137934196-867cf16c-b2bf-4fdd-967e-0d196aae30d4.jpg)

12. Uma vez criado o branch da nova atividade deveremos fazer o Check Out dessa branch, para que as alterações sejam realizadas nela;
![git_10](https://user-images.githubusercontent.com/74792203/137935163-3ac0174b-b4f8-49f6-9322-59b2b3411072.jpg)

13. Feito o check out na nova branch a árvore de commits deverá ficar como mostra a figura a seguir (Com a nova branch em negrito no mesmo ponto da branch dev):
![git_11](https://user-images.githubusercontent.com/74792203/137935859-d59a228a-77dd-47b6-87fe-aa58080af866.jpg)

### Alterações e commits da nova atividade

14. Agora podemos fazer as mudanças e implementações que a atividade exige. O ideal é que sejam sempre feitos commits de tempos em tempos. Para isso vamos rodar o comando "**git gui**". Este comando abrirá uma nova janela, listando todos os arquivos editados ou criados;
![git_12](https://user-images.githubusercontent.com/74792203/138032908-33fe526a-332e-4a97-956c-4029a48160ab.jpg)

15. A janela do **git gui** aberta será como a mostrada na figura a seguir. E conterá os arquivos editados/criados, as alterações destacadas nestes arquivos, os arquivos que você deseja comitar, e um espaço para preenchimento da mensagem de comit (obrigatória):                                                                
![git_13](https://user-images.githubusercontent.com/74792203/137943087-679b1184-30b2-48dc-852e-72f0347aeeba.jpg)

16. Para adicionar um arquivo ao commit, você deverá clicar no ícone do arquivo na lista de arquivos alterados. Uma vez clicado no ícone, este arquivo será removido do quadro "**Unstaged Changes**" e será adicionado ao quadro "**Staged Changes (Will commit)**", conforme mostra a figura a seguir:
![git_14](https://user-images.githubusercontent.com/74792203/137942703-5b8db783-f4ce-4b11-9dfc-3b4454b957f0.jpg)

### Padrões de mensagens de commits

17. O próximo passo será digitar uma mensagem ao commit e clicar em "**Commit**". A mensagem poderá seguir os seguintes padrões:
- **Com prefixo INT**: Que padroniza os commits de tempos em tempos, os quais não representam a finalização da atividade.                      
INT: Alterações.
- **Com prefixo FET**: Que representa os commits de uma nova **FEATURE**, ou atividade. Este deverá ser o commit final da atividade.    
FET: Alterações.
- **Com prefixo FIX**: Que representa os commits de correção de **BUGS** e/ou **FALHAS** do sistema. Este deverá ser o commit final da atividade.    
FIX: Alterações.                                                                                                                                
![git_15](https://user-images.githubusercontent.com/74792203/137942447-08552c62-f808-4a1e-9c4c-5657151b4390.jpg)

### Enviando as alterações para o GitHub

18. Uma vez feito o último commit da nova atividade poderemos enviar a branch para o servidor (Github). Para isto, executaremos o comando "**git push origin nome_da_branch**" no nosso caso, como mostra a figura a seguir:                                                                              
![git_16](https://user-images.githubusercontent.com/74792203/138032758-3557243f-b45c-49a5-87ca-addbe44472e7.jpg)

19. Para validar que o código foi enviado corretamente podemos abrir a janela de árvores de commit, com o comando "**gitk --all**" e validando que nossa branch encontra-se no mesmo ponto que a branch remota do GitHub, conforme mostra a figura a seguir:                                         
![git_17](https://user-images.githubusercontent.com/74792203/137944490-22231901-8419-484a-8e9a-93a78f3decc0.jpg)

## 3 - GitHub

### Criando o Pull Request

20. Depois de enviado o código ao GitHub, vamos criar um Pull Request no GitHub, para que o código seja revisado e integrado na branch dev. Vamos acessar o página do projeto no GitHub e clicar na aba "**Pull Requests**". Nesta aba serão listados os PR abertos. E também poderá ser visualizada a mensagem "CU-4b9rmm had recent pushes 7 minutes ago", com a opção "**Compare & pull request**". Deveremos clicar nessa opção.
![github_1](https://user-images.githubusercontent.com/74792203/137945924-05dd9443-8a40-44dd-85e1-fbc622125a3e.jpg)

21. Ao clicar na opção "**Compare & pull request**", será aberta a tela a seguir. Onde deveremos sempre selecionar as branches origem e destino, lembrando sempre que o destino deve ser sempre a branch dev. Deveremos também preencher o título do PR, o qual poderá conter a **TASK ID**, seguido do título da atividade no ClickUp. Em **reviewers **selecionar o desenvolvedor responsável por revisar seu código. E em Assignees clicar em **assign yourself**. E finalmente clicar em "**Create Pull Request**" Conforme mostra a figura a seguir:
![github_2](https://user-images.githubusercontent.com/74792203/137960727-47428ac9-6868-4047-81a2-c3d8a22256f9.jpg)

### Card com status Em revisão

22. Após criado o PR, podemos retornar ao click up e mover o card para "**In Review**", conforme mostra a figura a seguir:               
![clickup_3](https://user-images.githubusercontent.com/74792203/138032568-33dfe5c8-9ab5-43f2-97ab-f5584dc88f96.jpg)

# Revisão do código

23. Caso esteja revisando o código de um PR, o primeiro passo a ser realizado é baixar a branch do PR para sua máquina, criar a branch local com o mesmo nome e na sequência fazer o check out desta branch. Os comandos a serem executados podem ser visualizados em sequência na imagem a seguir:            
![git_18](https://user-images.githubusercontent.com/74792203/138029214-a7024cd4-f5af-4b34-a6f2-31cbbbacab78.jpg)

24. Verificar o funcionamento do código, validando se a execução da funcionalidade ocorre sem bugs, e se atende aos requisitos descritos no card do ClickUp;

25. Verificar a legibilidade do código, se o código apresenta fácil manutenção, se ele é extensível, se a formatação e o estilo estão coerentes;

26. Ter um único objetivo para seu code review garante que todos os participantes da revisão, sejam eles autores de código ou revisores, saibam o motivo da revisão e possam concentrar seus esforços para garantir que suas sugestões se encaixem nesse motivo.

27. Uma boa prática, é você mesmo antes de enviar pull request para alguém, realizar uma revisão no seu código para verificar se não esqueceu de nada e antecipar assim possíveis problemas que outra pessoas iriam identificar.

28. A melhor maneira de implementar um processo de revisão de código, que funcione para nós, é considerar:

 - Por que estamos fazendo revisões? Os revisores têm um trabalho mais fácil com um objetivo claramente definido, e os autores de código terão menos surpresas desagradáveis com o processo de revisão.

 - O que estamos procurando? Se temos um objetivo, podemos criar um conjunto mais enfocado de coisas para verificar ao revisar o código.

 - Quem está envolvido? Quem faz as revisões, quem é responsável pela resolução de conflitos de opinião e quem decide se o código está pronto? Quando analisamos e quando a revisão está completa? As revisões podem ocorrer iterativamente enquanto estiver trabalhando no código ou no final do processo. Uma revisão pode durar para sempre se não tivermos uma orientação clara sobre quando o código está finalmente pronto.

 - Depois que essas perguntas forem respondidas, poderemos criar um processo de revisão de código que funcione bem para a equipe. 

29. Lembre-se de que o objetivo de uma revisão deve ser colocar o código em produção e não provar como somos inteligentes.

30. Após revisar o código realizar os devidos comentários, caso necessário, através do GitHub;

31. Uma vez terminada a revisão, aprovar a revisão solicitada;

32. Uma vez recebida a aprovação da revisão, e resolvidos os possíveis conflitos (através do merge com a dev mais atualizada do GitHub) o desenvolvedor poderá realizar o merge do Pull Request, clicando em "**Merge pull request**" conforme mostra a figura a seguir:                                      
![github_3](https://user-images.githubusercontent.com/74792203/138032147-0ccaed65-2203-4824-9d56-dfeaea9ad0c5.jpg)

33. Neste momento o desenvolvedor poderá ir até o clickup e arrastar o card referente à atividade para "**Closed**", conforme mostra a figura a seguir:     
![clickup_4](https://user-images.githubusercontent.com/74792203/138032396-4d6e87ed-aa09-4d88-a829-5a4997b8dfe7.jpg)