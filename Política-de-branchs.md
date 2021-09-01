# Como funciona?

A branch de master foi bloqueada para quaisquer commits diretamente a ela, não será possível realizar force push dada a política. Isso é feito para impedir que códigos não funcionais quebrem algo que já está funcionando e em produção.
Após fazer a codificação na sua branch específica, realizar a solicitação de uma PR (Pull request) com descrição das modificações realizadas junto do nome da atividade responsável. É necessário duas aprovações em que foi realizado o code review para evitar que erros subam para a master.

# Nomenclatura de branches

Cada dev terá que criar uma branch baseada na master com suas iniciais do nome completo em maiúsculo, seguida de uma barra (/) e uma breve descrição da atividade, ex: YHK/CriarWiki
Uma vez criada a primeira branch, sempre criar as seguintes no mesmo princípio, **iniciais maiúsculas / descrição simples da atividade**. Fazer isso para manter um padrão de pastas ao realizar as pesquisas das branchs e também controle das atividades de cada dev para melhor monitoramento. 

## Resolução de conflitos

Para a nomenclatura ao realizar resolução de conflitos nas branches, não será tão diferente quanto a já conhecida, basta acrescentar um `MERGE` após as iniciais separando com um underline ( _ ), ex: YHK_MERGE/CriarWiki

# Criação das branches

Para aqueles que não possuem conhecimento git para a criação das branchs, basta estar alocado na branch master `git checkout master`, validar que a mesma esteja _up to date_ e realizar a seguinte chamada: `git branch <branch>` ou `git checkout -b <branch>`, no qual o segundo já realiza a criação e checkout para a branch. _Voalá_ sua branch estará criada e pronta para codificar!

## Criei a branch com nome errado, e agora?

Simples, é possível realizar a renomeação da branch. Basta seguir `git branch -m <old> <new>`, onde `<old>` é o nome atual da branch e `<new>` será a correção desse nome. Você não precisa especificar um nome de branch antigo se estiver renomeando o branch que está visualizando no momento, basta fazer `git branch -m <new>`.