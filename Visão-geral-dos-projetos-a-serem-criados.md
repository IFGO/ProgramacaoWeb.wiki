# Blog

Sistema Web gerenciador de artigos com interface administrativa acessível através de autenticação. O objetivo do blog é apresentar informações em artigos cadastrados pelos usuários. A interface administrativa contará com as seguintes funções:
* Gerenciamento de usuário: cada usuário deve possuir nome, email, senha e data de nascimento;
* Gerenciamento de artigos: cada artigo deve possuir título, conteúdo, autor, tags, data de cadastro e data de atualização;
 * Para cadastro de conteúdo deverá estar disponível editor de hipertexto (html).
 * O cadastro de tags deve ser realizado através de campo único, separando-as por virgula. Uma tag cadastrada em um artigo pode ser aproveitada em outro (sem cadastros redundantes).
* As telas de gerenciamento devem permitir inserção, atualização, listagem e exclusão.

A interface de visualização (disponível sem autenticação) deverá exibir todos os artigos com possibilidade de categorização por tag. 
Desejável:
* Interface responsiva e com atualizações através de AJAX. 
* Possibilidade de realização de comentários em cada artigo com nome, conteúdo e data de postagem.

# Loja Virtual
Sistema Web para gerenciamento de produtos, com possibilidade de armazenamento de produtos em carrinho de compras e exibição de orçamento para compra. O sistema deverá ter interface administrativa (acessível através de login) contendo as seguintes funcionalidades:
* Gerenciamento de produtos: cada produto deve conter nome, foto, descrição, data de cadastro, categoria e valor;
* Gerenciamento de categorias: cada categoria deverá conter nome e descrição.

A interface de visualização dos produtos na loja deverá exibir todos os produtos com possibilidade de filtragem por categoria. Desejável interface responsiva e com atualizações através de AJAX.

# Chat
Sistema para envio de mensagens entre usuários através da Web. O sistema deverá possuir interface que possibilite o envio e recebimento de mensagens, além da listagem de todos os usuários que estiverem conectados. Haverá interface administrativa para cadastro de usuários com nome, e-mail e senha. Para acesso ao sistema o usuário deverá se autenticar com e-mail e senha. Em seguida deverá ser exibida uma tela listando todos os usuários e seu status (on-line ou off-line). Ao clicar em um usuário o sistema deve requisitar todo o histórico de conversas entre os dois usuários e disponibilizar caixa para envio de uma nova mensagem. Cada mensagem possui remetente, destinatário, conteúdo e data e hora de envio. O sistema deverá verificar por novas mensagens de tempos em tempos e exibir para os respectivos destinatários. Desejável interface responsiva.
* Dica: para construção desse sistema é indispensável a utilização de AJAX.