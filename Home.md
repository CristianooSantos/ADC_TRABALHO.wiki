# Biblioteca CAFH



![Biblioteca](https://th.bing.com/th/id/R.6bfe6615f3db60645ba691a0e2ad1b88?rik=O0Cc0FG48QfQpw&pid=ImgRaw&r=0)

## Visão Geral do Sistema

O **Sistema de Gestão de Biblioteca** é uma aplicação que permite gerenciar livros, leitores, funcionários e empréstimos de uma biblioteca. Ele oferece funcionalidades como:
 
- Cadastro de livros e leitores.
- Gerenciamento de empréstimos e devoluções de livros.
- Geração de relatórios sobre as atividades da biblioteca.
- Sistema de notificações para avisar sobre devoluções de livros e demais eventos importantes.

## Estrutura do Código
 
O sistema é composto por vários módulos, cada um responsável por uma parte da funcionalidade do sistema. Aqui estão as principais classes e suas responsabilidades:
 
- **Livro**: Gerencia os dados dos livros, incluindo seu cadastro, atualização, deleção, e empréstimos.
- **Leitor**: Gerencia os leitores da biblioteca, incluindo informações pessoais e empréstimos.
- **Funcionário**: Gerencia os funcionários da biblioteca e suas atividades.
- **Empréstimo**: Gerencia os empréstimos de livros pelos leitores.

## Módulos e Classes ([Ir para Métodos e Classes](Métodos-e-Classes.md))

Os **módulos** e **classes** são conceitos fundamentais em programação orientada a objetos, sendo utilizados para organizar e estruturar o código de forma modular e reutilizável.

- **Módulos** são arquivos de código que contêm definições de classes, funções e variáveis. Eles permitem a separação lógica de diferentes partes do código, facilitando a manutenção e a organização do software.

- **Classes** são templates (ou moldes) que definem objetos no sistema, encapsulando atributos e comportamentos. Elas permitem criar instâncias (objetos) com características e ações específicas, organizando de forma eficiente o comportamento de entidades dentro de uma aplicação.

Neste contexto, os módulos e as classes são utilizados para gerenciar os diferentes aspectos do sistema, como livros, leitores, funcionários e empréstimos, permitindo que as funcionalidades sejam implementadas de forma clara e estruturada.


## Fluxo Principal

O sistema funciona de maneira interativa por meio de menus, onde o usuário pode escolher entre as opções de gerenciamento de livros, leitores, funcionários e empréstimos, além de gerar relatórios mensais e realizar operações de carga e salvamento de dados.

O fluxo principal começa com a função `menu_principal()`, que apresenta as opções ao usuário e redireciona para os menus específicos.

## Gerenciamento do Projeto

A gestão do projeto do trabalho prático utiliza a metodologia **Agile/Scrum**. Durante a primeira parte do projeto, o Backlog foi desenvolvido com as funcionalidades a serem implementadas, como a criação das classes de gestão de livros, leitores e empréstimos, além das funcionalidades de geração de relatórios.

## Exemplo de Uso

Para rodar o sistema, basta executar o arquivo `main.py`, que iniciará o menu principal:

```bash
$ python main.py
```

### Algumas funcionalidades principais:
1. **Cadastrar um livro**:
   - Selecione a opção para adicionar um novo livro no menu de livros.
   - Preencha os detalhes, como título, autor e ISBN.

2. **Registrar um empréstimo**:
   - No menu de empréstimos, selecione a opção para criar um novo empréstimo, e forneça o ISBN do livro, o número do leitor e o ID do funcionário.

3. **Gerar relatório mensal**:
   - No menu principal, escolha a opção de gerar relatório mensal para ver o total de livros, leitores, empréstimos e livros devolvidos.

## Criação e Carregamento de Dados de Teste

O sistema inclui a funcionalidade de criar dados de teste com a função `criar_dados_teste()`, que popula o sistema com livros, leitores, funcionários e empréstimos de exemplo.

Para carregar os dados de teste, basta chamar a função dentro do menu:

```python
criar_dados_teste()
```

Isso criará livros, leitores e funcionários fictícios para simular o funcionamento do sistema.

## Relatórios

O sistema gera relatórios sobre várias atividades da biblioteca, como:

- **Relatório Mensal**: Detalha o número de livros, leitores e empréstimos no mês, além de destacar o livro mais popular.
- **Relatório de Livros Mais Emprestados**: Mostra quais livros foram mais solicitados durante o período.

---
