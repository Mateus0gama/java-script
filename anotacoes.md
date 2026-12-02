Aula 01
Introdução ao curso de JavaScript

Aula 02
O que é JavaScript e para que serve

Aula 03
História de JavaScript e sua evolução

Aula 04
Primeiras instruções de JavaScript

Aula 05
Criação do primeiro exercício usando JavaScript

Aula 06
Variáveis e Tipo primitivos de dados

Aula 07
Tratamento de dados
Existem três tipos principais tipos primitivos: number, string, boolan.

Tratamento String - Number:
Number.parseInt() - No momento da declaração definimos o tipo de dados que será manipulado - Número Inteiro.
Number.parseFloat() - No momento da declaração definimos o tipo de dados que será manipulado - Número Real.
Number(n) - A linguagem de programação quem decide se será Int ou Float.

1 - Podemos definir a variável direto na declaração da variável;
var n1 = Number.parseInt(window.prompt("Digite o primeiro número:"));
2 - Podemos mudar o tipo da variável quando iremos fazer a soma ou a manipulação dos dados;

Tratamento Number - String:
String(variável) - Transformando a variável em uma String
variável.toString() - Transformando a variável em uma String

Formatação Strings:
variável.length - Podemos descobrir quantos caracteres a string possui
variável.toUpperCase() - Colocamos todas as letras maiúscula dentro da string
variável.toLowerCase() - Colocamos todas as letras minúsculas dentro da string

Formatação de Numbers:
variável.toFixed(QTD casa decimal) - Para podermos decidir quantas casas decimais exibir
varivável.tolocaleString('pt-br', {style: 'currency', currency: 'MOEDA DESEJADA'}) - Para exibirmos formatações padrões de acordo com a região.

<strong>Templet String - Usado para simplificar a manipulação de texto ao permitir expressões embutidas diretamente no código, eliminando a necessidade de concatenação com o operador.</strong>

Aula 08
Operadores Parte - 1 + = Soma
_ = Subtração
/ = Divisão
_ = Mutiplicação

Aula 09
Operadores Parte - 2
