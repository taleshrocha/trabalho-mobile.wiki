# Requisitos
### 1. Existir troca de informações entre componentes: pai-filho (parâmetro) e filho-pai (funções de retorno);
### 2. Modelar 4 entidades;
### 3. Ter 3 widgets stateful;
### 4. Ter 5 telas e pelo menos duas devem receber objeto que faça referência a alguma entidade da aplicação;
### 5. deve conter pelo menos dois componentes visuais que implementam recursos de navegação no aplicativo: TabBar, BottomNavigationBar, Drawer, Modal e etc.

# Entidades
  ## Pessoa
    campo number id
    campo string nome

  ## Usuário
    campo number id
    campo Pessoa pessoa
    campo string email
    campo string senha
    campo List<Objeto> objetos

  ## Objeto
    campo number id
    campo string nome
    campo string descrição

  ## Grupo
    campo number id
    campo List<usuario> usuarios
