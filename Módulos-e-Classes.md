## Módulos e Classes ([Voltar para a Home](Home.md))
 
### Livro

A classe `Livro` gere os livros da biblioteca, permitindo que registe, consulte, atualize e exclua informações sobre os livros, além de possibilitar verificar a disponibilidade de cada um.

#### Atributos Principais:
- `isbn`: ISBN do livro.
- `titulo`: Título do livro.
- `autor`: Autor do livro.
- `categoria`: Categoria do livro.
- `disponibilidade`: Indica se o livro está disponível ou emprestado.

#### Métodos Principais:

- `__init__(self, isbn, titulo, autor, categoria, disponibilidade=True)`:  
  Inicializa um novo objeto `Livro`, atribuindo as informações principais sobre o livro.

- `salvar(self)`:  
  Salva o livro no sistema, adicionando-o à coleção de livros.

- `atualizar(self)`:  
  Atualiza as informações de um livro já existente.

- `deletar(self)`:  
  Exclui um livro do sistema.

- `listar_todos()`:  
  Lista todos os livros registados no sistema, mostrando detalhes como ISBN, título, autor e categoria.

- `verificar_disponibilidade(self)`:  
  Verifica se o livro está disponível para empréstimo.

#### Descrição Detalhada dos Métodos

- **`__init__`**:  
  Este método construtor inicializa um novo livro, recebendo como parâmetros o ISBN, título, autor, categoria e, opcionalmente, a disponibilidade (que por padrão é `True`, indicando que o livro está disponível).

- **`salvar()`**:  
  Adiciona o livro ao sistema. O livro é registado na coleção de livros da biblioteca.

- **`atualizar()`**:  
  Atualiza as informações de um livro existente no sistema, como título, autor ou categoria.

- **`deletar()`**:  
  Exclui o livro do sistema. Caso o livro não seja encontrado, exibe uma mensagem de erro.

- **`listar_todos()`**:  
  Exibe uma lista completa de todos os livros registados, incluindo informações como ISBN, título, autor e categoria.

- **`verificar_disponibilidade()`**:  
  Verifica se o livro está disponível para empréstimo, retornando `True` se estiver disponível e `False` caso contrário.

### Exemplo de Utilização

- **Criando um novo livro**

    livro = Livro("978-3-16-148410-0", "O Hobbit", "J.R.R. Tolkien", "Fantasia")
    livro.salvar()

- **Listando todos os livros**

    Livro.listar_todos()

- **Atualizando um livro**

    livro.titulo = "O Senhor dos Anéis"
    livro.atualizar()

- **Verificando a disponibilidade de um livro**

    livro.verificar_disponibilidade()

- **Excluindo um livro**

    livro.deletar()


### Leitor

A classe `Leitor` gere as informações dos leitores da biblioteca, permitindo adicionar, consultar, atualizar e excluir leitores.

#### Atributos Principais:
- `numero_leitor`: Número identificador único do leitor.
- `nome`: Nome do leitor.
- `email`: Email do leitor.
- `telefone`: Número de telefone do leitor.
- `livros_emprestados`: Lista de livros emprestados ao leitor.

#### Métodos Principais:

- `__init__(self, numero_leitor, nome, email, telefone)`:  
  Inicializa um novo objeto `Leitor`, atribuindo um número identificador e as informações principais sobre o leitor.

- `salvar(self)`:  
  Adiciona o leitor ao sistema, registando seus dados.

- `atualizar(self)`:  
  Atualiza as informações de um leitor existente.

- `deletar(self)`:  
  Exclui o leitor do sistema.

- `listar_todos()`:  
  Lista todos os leitores registados no sistema, mostrando informações como nome, email e telefone.

- `emprestar_livro(self, livro)`:  
  Registra um empréstimo de livro para o leitor.

#### Descrição Detalhada dos Métodos

- **`__init__`**:  
  Este método construtor inicializa um novo leitor, recebendo como parâmetros o número do leitor, nome, email e telefone.

- **`salvar()`**:  
  Adiciona o leitor ao sistema, permitindo que ele possa ser associado a empréstimos de livros.

- **`atualizar()`**:  
  Atualiza as informações de um leitor existente, como nome, email ou telefone.

- **`deletar()`**:  
  Exclui um leitor do sistema. Caso o leitor tenha livros emprestados, a ação pode ser impedida ou gerar um aviso.

- **`listar_todos()`**:  
  Exibe uma lista completa de todos os leitores registados, incluindo o nome e as informações de contacto.

- **`emprestar_livro(livro)`**:  
  Registra o empréstimo de um livro para o leitor, associando o livro ao leitor e registrando o empréstimo no sistema.

### Exemplo de Utilização

- **Criando um novo leitor**

    leitor = Leitor("12345", "Maria Silva", "maria@email.com", "912345678")
    leitor.salvar()

- **Listando todos os leitores**

    Leitor.listar_todos()

- **Atualizando um leitor**

    leitor.nome = "Maria Oliveira"
    leitor.atualizar()

- **Excluindo um leitor**

    leitor.deletar()

### Funcionário

A classe `Funcionario` gere as informações dos funcionários da biblioteca, permitindo adicionar, consultar, atualizar e excluir funcionários, além de atribuir funções e gerar relatórios de atividades.

#### Atributos Principais:
- `id_funcionario`: Identificador único do funcionário.
- `nome`: Nome do funcionário.
- `cargo`: Cargo ou função desempenhada pelo funcionário.
- `data_admissao`: Data de admissão do funcionário.
- `livros_emprestados`: Lista de livros que o funcionário gerencia ou acompanha.

#### Métodos Principais:

- `__init__(self, id_funcionario, nome, cargo, data_admissao)`:  
  Inicializa um novo objeto `Funcionario`, atribuindo um ID único e as informações principais sobre o funcionário.

- `salvar(self)`:  
  Adiciona o funcionário ao sistema, registando suas informações.

- `atualizar(self)`:  
  Atualiza as informações de um funcionário existente.

- `deletar(self)`:  
  Exclui o funcionário do sistema.

- `listar_todos()`:  
  Lista todos os funcionários registados no sistema, mostrando informações como nome, cargo e data de admissão.

- `atribuir_funcoes(self, funcoes)`:  
  Atribui funções ou responsabilidades a um funcionário.

- `gerar_relatorio_atividades(self)`:  
  Gera um relatório detalhado das atividades realizadas por um funcionário, como empréstimos ou atualizações de registros.

#### Descrição Detalhada dos Métodos

- **`__init__`**:  
  Este método construtor inicializa um novo funcionário, recebendo como parâmetros o ID do funcionário, nome, cargo e data de admissão.

- **`salvar()`**:  
  Adiciona o funcionário ao sistema, permitindo sua atribuição a funções e responsabilidades.

- **`atualizar()`**:  
  Atualiza as informações de um funcionário existente, como cargo ou dados pessoais.

- **`deletar()`**:  
  Exclui um funcionário do sistema. Caso o funcionário tenha responsabilidades ativas, como livros emprestados, a ação pode ser impedida.

- **`listar_todos()`**:  
  Exibe uma lista completa de todos os funcionários registados, incluindo nome, cargo e data de admissão.

- **`atribuir_funcoes(funcoes)`**:  
  Atribui funções ou responsabilidades a um funcionário, como gerenciar empréstimos ou manter registros.

- **`gerar_relatorio_atividades()`**:  
  Gera um relatório detalhado sobre as atividades do funcionário, como empréstimos realizados, livros disponíveis e registros atualizados.

### Exemplo de Utilização

- **Criando um novo funcionário**

    funcionario = Funcionario("98765", "Carlos Souza", "Bibliotecário", "2022-03-01")
    funcionario.salvar()

- **Listando todos os funcionários**

    Funcionario.listar_todos()

- **Atualizando um funcionário**

    funcionario.cargo = "Gerente"
    funcionario.atualizar()

- **Atribuindo funções ao funcionário**

    funcionario.atribuir_funcoes(["Gestão de livros", "Atendimento ao público"])

- **Gerando relatório de atividades**

    funcionario.gerar_relatorio_atividades()

- **Excluindo um funcionário**

    funcionario.deletar()

### Empréstimo

A classe `Emprestimo` gere os empréstimos de livros, permitindo que registe, consulte, atualize e exclua informações relacionadas com os empréstimos, além de possibilitar salvar e carregar os dados a partir de ficheiros binários.

#### Atributos Principais:
- `emprestimos`: Dicionário que armazena todos os empréstimos registados, com IDs únicos como chave.
- `contador_emprestimos`: Contador sequencial que gera IDs únicos para os empréstimos.
- `isbn_livro`: ISBN do livro emprestado.
- `numero_leitor`: Número identificador do leitor que realizou o empréstimo.
- `id_funcionario`: Identificador do funcionário responsável pelo empréstimo.
- `data_emprestimo`: Data em que o empréstimo foi realizado.
- `data_devolucao`: Data prevista para devolução do livro.

#### Métodos Principais:

- `__init__(self, isbn_livro, numero_leitor, id_funcionario, data_emprestimo=None, data_devolucao=None)`:  
  Inicializa um novo objeto `Emprestimo`, atribuindo um ID único e definindo as informações sobre o empréstimo.

- `salvar(self)`:  
  Salva o empréstimo atual no dicionário `emprestimos`.

- `obter(id_emprestimo)`:  
  Obtém os dados de um empréstimo pelo seu ID. Retorna o objeto do empréstimo ou `None` se não encontrado.

- `deletar(id_emprestimo)`:  
  Remove um empréstimo do sistema pelo ID fornecido.

- `listar_todos()`:  
  Lista todos os empréstimos registados no sistema, exibindo informações detalhadas sobre cada um deles.

- `salvar_em_arquivo(arquivo)`:  
  Salva todos os empréstimos num ficheiro binário, permitindo armazenamento persistente.

- `carregar_de_arquivo(arquivo)`:  
  Carrega empréstimos de um ficheiro binário previamente salvo, restaurando os dados no sistema.

#### Descrição Detalhada dos Métodos

- **`__init__`**:  
  Este método construtor inicializa um novo empréstimo, recebendo como parâmetros o ISBN do livro, o número do leitor, o ID do funcionário e, opcionalmente, as datas do empréstimo e devolução.

- **`salvar()`**:  
  Adiciona o empréstimo ao dicionário `emprestimos`, usando um ID único, e exibe uma mensagem de sucesso.

- **`obter(id_emprestimo)`**:  
  Permite recuperar os detalhes de um empréstimo específico pelo ID. Retorna o empréstimo correspondente ou `None` se o ID não for encontrado.

- **`deletar(id_emprestimo)`**:  
  Exclui um empréstimo do dicionário `emprestimos` pelo ID. Se o ID não for encontrado, exibe uma mensagem de erro.

- **`listar_todos()`**:  
  Exibe uma lista completa de todos os empréstimos registados no sistema, incluindo informações como o ISBN do livro, o número do leitor e as datas do empréstimo e devolução.

- **`salvar_em_arquivo(arquivo)`**:  
  Grava todos os empréstimos atuais num ficheiro binário. Isto permite armazenar os dados para utilização posterior.

- **`carregar_de_arquivo(arquivo)`**:  
  Lê e carrega os dados dos empréstimos a partir de um ficheiro binário. Se o ficheiro não existir, exibe uma mensagem de erro.

### Exemplo de Utilização

- **Criando um novo empréstimo**

    emprestimo = Emprestimo("978-3-16-148410-0", "12345", "98765")
    emprestimo.salvar()

- **Listando todos os empréstimos**

    Emprestimo.listar_todos()

- **Salvando os empréstimos num ficheiro**

    Emprestimo.salvar_em_arquivo("emprestimos.dat")

- **Carregando os empréstimos de um ficheiro**

    Emprestimo.carregar_de_arquivo("emprestimos.dat")
