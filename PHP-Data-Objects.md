### Guia de Estilo

# 2.4.2 PHP Data Objects(PDO)
O PDO veio para solucionar a migração de um banco de dados para outro, do MySQL para o PostgreSQL, por exemplo. O PDO é uma camada de abstração de acesso a dados, onde os métodos de manipulação de dados são independentes do SGDB que você está utilizando, ou seja, podemos usar as mesmas funções para executar queries e consultar dados.
O PDO veio no PHP 5.1 e dá suporte a vários sistemas gerenciadores de banco de dados, como MySQL, PostgreSQL, SQlite, Informix, Oracle, SQL Server, IBM e etc.
A conexão com um banco de dados através do PDO se dá durante a criação de um objeto da classe PDO, passando informações de conexão com o banco na forma de um DSN (Data Source Name), além das credencias de acesso, como mostra o próximo exemplo.
```PHP
<?php
    // MySQL $db = new PDO("mysql:host=localhost;dbname=banco", "root", "senha");

    // PostgreSQL

    $db = new PDO("pgsql:host=localhost;dbname=banco", "root", "senha");

    // SQLite

    $db = new PDO("sqlite:banco.sqlite");
?>
```
Veja que criamos a $db que guarda um objeto da classe PDO e entre parênteses passamos o host, nome do banco, usuário e senha. Uma vez que o objeto da classe PDO tenha sido instanciado, conectamos em nosso banco. Para desconectar, basta "matarmos" o objeto ou aguardar que ele seja morto automaticamente ao final de nosso script, como podemos ver a seguir:
```PHP
<?php
    $db = new PDO("mysql:host=localhost;dbname=banco", "root", ""); //É recomendado que a instância do PDO seja passada por parâmetro.
    unset($db);
?>
```
Veja que utilizamos o unset para encerrar a conexão.

#### Executando Comandos
Depois de conectados temos a nossa disposição uma série de métodos para lidar com o banco. Utilizando a linguagem SQL, vamos fazer o uso do método exec, de acordo com o código do próximo exemplo.
```PHP
<?php  
    $db = new PDO("mysql:host=localhost;dbname=banco", "root", ""); //É recomendado que a instância do PDO seja passada por parâmetro.

    $db->exec("CREATE TABLE clientes(id INT AUTO_INCREMENT, nome VARCHAR(255), email VARCHAR(255)) ");
?>
```
Veja que acessamos o método exec através de nossa conexão com o “->” e criamos uma tabela chamada clientes com os campos id, nome e email.

#### Fazendo Consultas
Para fazer consultas usamos o método query, que executa um comando SQL e traz para nós linhas de um banco de dados. Veja o próximo exemplo.
```PHP
<?php
    $db = new PDO("mysql:host=localhost;dbname=banco", "root", ""); //É recomendado que a instância do PDO seja passada por parâmetro.

    $dados = $db->query("SELECT * FROM clientes");
?>
```
Veja que dentro da $dados é executada uma query que traz todos os dados da tabela clientes. Podemos ainda acessar nossos dados através dos métodos fetch e fetchAll.
O método fetch retorna apenas um resultado para nós, enquanto o fetchAll irá retornar todos os resultados. Estes métodos retornam tanto um array quando um objeto, dependendo dos parâmetros especificados, como exemplo a seguir.
```PHP
<?php
    $db = new PDO("mysql:host=localhost;dbname=banco", "root",""); //É recomendado que a instância do PDO seja passada por parâmetro.
    $dados = $db->query("SELECT * FROM clientes");
    $todos = $dados->fetchAll();
    $um = $dados->fetch();

    print_r($todos);
    print_r($um);
?>
```
Note que, por padrão, os métodos retornam índices associativos e numéricos. Podemos fazer com que somente índices associativos sejam mostrados ou apenas numéricos, como mostra o código a seguir
```PHP
<?php
    $db = new PDO("mysql:host=localhost;dbname=banco", "root",""); //É recomendado que a instância do PDO seja passada por parâmetro.
    $dados = $db->query("SELECT * FROM clientes");
    $assoc = $dados->fetchAll(PDO::FETCH_ASSOC);
    $num = $dados->fetchAll(PDO::FETCH_NUM);

    print_r($assoc);
    print_r($num);
?>
```
Veja que na $assoc queremos que seja retornado resultados em índices associativos, enquanto que na $num retorna apenas índices numéricos.

#### Transações
Transações são uma sequência de operações feitas em um sistema gerenciador de banco de dados. As transações têm o objetivo de proporcionar uma maneira de recuperar informações a partir de um desastre. Uma transação de banco de dados deve possuir atomicidade, consistência, isolamento e durabilidade (ACID).

Imagine um sistema onde temos que inserir dados em tabelas de estoque, pedido, cliente e logística. O cliente pagou e tudo foi inserido aparentemente bem no sistema, mas não foi inserido o pedido de entrega na tabela de logística. Temos um problema agora, certo?!

As transações evitam esse tipo de problema através do método beginTransaction do PDO. Utilizamos do try-catch, que simplificando seria como: tente, falhando, pegue. No try, após chamarmos o método, os comandos serão feitos para que possam ser executados. O PDO irá esperar pelo método commit para efetivar os comandos no banco de dados. Entretanto pode ocorrer erros e nem todos os comandos serão efetuados, neste caso entramos no catch, no qual será tratado o comando rollback para anular os comandos e desfazer tudo que foi feito. Veja o próximo exemplo.
```PHP
<?php

        $db = new PDO("mysql:host=localhost;dbname=banco", "root", ""); // É recomendado que a instância do PDO seja passada por parâmetro.
    
    try {

        $db->beginTransaction();
        $db->exec("UPDATE pedidos SET compra = 5641");
        $db->exec("UPDATE clientes SET compra = 5641 ");
        $db->exec("INSERT INTO logística(compra) VALUES (5641)");
    
        $db->commit();
        // Caso tudo tenha dado certo
    
    } catch (Exception $e) {
            $connection->rollback();
            return false;
       // Caso não deu certo $db->rollback(); 
    }
```
#### Prepared Statements
Statements são comandos SQL pré-construídos e garantem que nenhuma query que foi preparada sofra um ataque SQL injection, ou seja, um ataque baseado na manipulação do código SQL pela inserção de informações em uma query.

O método prepare da classe PDO, o método prepare é utilizado com a ideia de apenas iniciar a query e aguardar pela inclusão de valores posteriormente. 

O PDO possui um método chamado prepare que, ao utilizá-lo, o comando não será executado, apenas preparado para ser executado depois. O método prepare retorna um objeto da classe PDOStatement para que, quando utilizamos esse método, precisamos criar placeholders que serão substituídos pelos valores que queremos que estejam naquela query. Veja o próximo exemplo.
```PHP
<?php
    $db = new PDO("mysql:host=localhost;dbname=banco", "root", "");

    $statement = $db->prepare("INSERT INTO posts (titulo, conteudo) VALUES
     (?, ?)");
```
Note que as interrogações são nossos placeholders, que serão substituídos por variáveis. Para executarmos as statements usamos o método execute, passando como parâmetro um array de variáveis que substituirão os placeholders, como mostra o exemplo a seguir.
```PHP
<?php
    $db = new PDO("mysql:host=localhost;dbname=banco", "root", "");
    $statement = $db->prepare("INSERT INTO posts (titulo, conteudo) VALUES (?, ?)");
    $statement->execute(array("Arroz", "Meu primeiro item!"));
    $statement->execute(array("Feijão", "Meu segundo item!"));
    $statement->execute(array("Tomate", "Meu terceito item!"));
```
Note que temos apenas uma query, mas iremos executar três vezes com três valores diferentes. Estamos passando um array de informações para o método execute, que pegará essas informações e colocará no lugar das interrogações, ou seja, os placeholders.