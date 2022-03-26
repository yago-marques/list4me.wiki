### Primeiro acesso?
Sempre que o usuário executa o List4Me, uma função de verificação é ativada, essa função basicamente identifica se o usuário é novo (primeiro acesso) ou não, mas como? 
O list4me trabalha com uma base de dados local, então para funcionar corretamente, o programa cria o seguinte diretório: `~/Documents/List4Me` e dentro desse diretório, cria o arquivo `data.json`. Se esse diretório não existir na máquina do usuário, significa que trata-se de um primeiro acesso, então o software cria esse diretório e já registra a primeira tarefa do usuário, caso contrário, o software identifica que não é um primeiro acesso e segue o fluxo normal de usabilidade.

### Menu
O menu serve, basicamente, para o usuário escolher qual ação que o software deve executar, no menu do list4me existem as seguintes opções: 
```
(1) - Adicionar nova tarefa
(2) - Remover uma tarefa
(3) - Remover um contexto
(4) - Atualizar uma atividade
(5) - Listar tarefas
(6) - Marcar tarefa como concluída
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

### Listar tarefas
1. Ao selecionar essa opção, o software lista os contextos existentes e pergunta ao usuário em qual contexto deseja listar as tarefas
2. Depois de saber o contexto escolhido o software mostra as seguintes opções de listagem:
```
(1) - Tarefas para fazer
(2) - Tarefas feitas
(3) - Todas as tarefas
```
3. De acordo com a escolha de usuário, o software faz uma listagem de tarefas

### Marcar tarefa como concluída
1. Ao selecionar essa opção, o software lista os contextos existentes e pergunta ao usuário qual o contexto da tarefa que deseja marcar como concluída
2. Após saber o contexto, o software lista as tarefas não feitas desse contexto e pergunta ao usuário qual delas deseja marcar como feita
3. Depois de saber o contexto e a tarefa, o software marca a atividade como feita e salva a informação no arquivo JSON local