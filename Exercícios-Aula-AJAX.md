AJAX é um acrônimo para _**Asynchronous Javascript and XML**_. Trata-se de um mecanismo do Javascript para realização de requisições assíncronas na Web. Este recurso foi essencial para a ascensão da segunda geração da Web: a Web Social. Para mais detalhes sobre o AJAX acesse: http://www.w3schools.com/ajax/

> Os exemplos da aula podem ser acessados em: https://github.com/IFGO/ProgramacaoWeb/tree/master/AulaAjax

### Exercícios para praticar em casa:

1. Instale o WAMP em sua máquina: 
 * Windows 32 bits: http://sourceforge.net/projects/wampserver/files/WampServer%202/Wampserver%202.5/wampserver2.5-Apache-2.4.9-Mysql-5.6.17-php5.5.12-32b.exe/download
 * Windows 64 bits: http://sourceforge.net/projects/wampserver/files/WampServer%202/Wampserver%202.5/wampserver2.5-Apache-2.4.9-Mysql-5.6.17-php5.5.12-64b.exe/download

1. Crie um arquivo index.html contendo um campo de texto e um botão. Defina um _label_ "Buscar nome:" para o campo de texto.
 * Coloque o arquivo HTML gerado na pasta **ajax** dentro de www no WAMP e acesse-o pelo navegador: http://localhost/ajax/index.html

1. Baixe o arquivo [nomes.php](https://raw.githubusercontent.com/IFGO/ProgramacaoWeb/9ea8b22f89e59d639dd99f4b53b0c56951535a46/AulaAjax/nomes.php) e coloque-o na mesma pasta **ajax**.

1. Altere o arquivo `index.html` inserindo javascript para fazer uma requisição assíncrona ao arquivo `nomes.php` passando o parâmetro `nome` (por exemplo: nomes.php?nome=Ana). A requisição deverá ser feita sempre que o botão for pressionado.
 * A resposta dessa requisição deverá ser uma página com o JSON de um vetor contendo os nomes. Utilizando a função `eval()` execute a resposta, resultando em uma variável contendo o vetor requisitado. 
 * A resposta da requisição assíncrona, originalmente será uma string. Para que um JSON recebido através de uma requisição assíncrona, seja interpretado corretamente, é necessário executá-lo. A função `eval()` é capaz de executar um código contido em uma string.
    * Para melhor entendimento da função `eval` faça o teste: `eval("alert(\"Comando dentro de string\")");` em seu javascript.
    * Para executar um JSON retornado por uma requisição assíncrona, utilize a seguinte sintaxe:
      
        > `eval("resultado = "+xmlHttp.responseText);`
      
       Neste caso a variável `resultado` passará a conter o vetor retornado na requisição.

1. Crie javascript que construa uma listagem não ordenada exibindo todos os nomes retornados na requisição assíncrona. Ao fazer a requisição, o conteúdo do campo texto deve ser enviado como parâmetro (nome). Toda vez que o botão for clicado a lista deverá ser refeita, de acordo com a resposta da requisição. Faça como no exemplo:

![Exemplo AJAX](exemplo-ajax.png)