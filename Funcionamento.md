### Primeiro acesso?

### Menu
O menu serve, basicamente, para o usuário escolher qual ação deseja que o software execute, no menu do list4me existem as seguintes opções: 
```
(1) - Adicionar nova tarefa
(2) - Remover uma tarefa
(3) - Remover um contexto
(4) - Atualizar uma atividade
(5) - Listar tarefas
(6) - Marcar tarefa como concluida
(0) - Sair
```
Após a execução de uma das funções escolhidas, o software limpa o terminal e novamente exibe o menu para que o usuário solicite outra escolha, a menos que o usuário escolha sair do programa.

### Adicionar uma tarefa
1. Ao selecionar essa opção, o software lista os contextos existentes e pergunta ao usuário em qual contexto deseja adicionar uma tarefa, dando também a opção de criar um novo contexto.
2. Após a escolha ou a criação de um contexto, o software vai permitir que o usuário preencha os campos obrigatórios para a criação de uma nova tarefa
3. Depois de receber os dados da tarefa, as informações vão ser registradas no arquivo JSON local 

### Remover uma tarefa
1. Ao selecionar essa opção, o software lista os contextos existentes e pergunta ao usuário em qual contexto deseja remover uma tarefa
2. Após a escolha de um contexto, o software lista todas as atividades daquele contexto e pergunta ao usuário qual tarefa deseja remover
3. Depois de receber os dados referentes a tarefa que o usuário deseja remover, a tarefa escolhida é removida do arquivo JSON local

### Remover um contexto
1. Ao selecionar essa opção, o software lista os contextos existentes e pergunta ao usuário em qual contexto deseja remover uma tarefa
2. Depois de receber os dados referentes ao contexto que o usuário deseja remover, o contexto é removido do arquivo JSON local, junto com todas as tarefas que existiam nesse contexto

### Atualizar uma atividade
1. Ao selecionar essa opção, o software exibe um mini menu com as seguintes opções:
```
(1) - Contexto
(2) - Tarefa
```
2. Após exibir as opções de mudança, o usuário pode escolher entre atualizar o nome de um contexto ou alterar alguma propriedade de uma tarefa
3. Depois de saber o que o usuário deseja alterar, o software vai perguntar qual contexto/tarefa o usuário deseja modificar
4. Se o usuário escolheu modificar uma tarefa, o software vai perguntar qual propriedade da tarefa o usuário deseja modificar
5. O software vai permitir que o usuário escolha um novo valor para o item escolhido
6. As alterações serão refletidas no arquivo JSON local 