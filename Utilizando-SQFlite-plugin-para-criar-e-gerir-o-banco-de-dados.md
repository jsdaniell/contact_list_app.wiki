# Descrição de algumas funcionalidades do plugin SQFlite

Pra facilitar disponibilizei o código no Github Gist, você pode acessar por esse [link](https://gist.github.com/jsdaniell/84d534e5a4ac8b44fb5b51f3f5cf7ac4).

### Dependências

```dart
import 'package:path/path.dart';
import 'package:sqflite/sqflite.dart';
```
Como utilizamos o código do Flutter para compartilhar entre as plataformas Android e IOS, utilizamos o pacote [path](https://pub.dartlang.org/packages/path) da biblioteca do Dart para localizar de forma mais automatica os locais padrões de cada _device_ para alocar o banco de dados.

E para completar utilizamos o plugin [sqflite](https://pub.dartlang.org/packages/sqflite) para criar e manipular o banco de dados.

### Definindo as colunas que vão compor o db com variáveis

```dart
final String contactTable = "contactTable";
final String idCol = "idCol";
final String nameCol = "nameCol";
final String emailCol = "emailCol";
final String phoneCol = "phoneCol";
final String imgCol = "imgCol";
```

Aqui é onde começa a primeira definição sobre as colunas que vão compor o banco, cada variável tem o mesmo nome e valor, respectivos a coluna (o nome e valor das variáveis podem ser alterados). Lembre-se neste caso, cada variável representa uma **String** com o seu mesmo nome como valor, por quê o que o banco vai utilizar para compor o nome das colunas é seu respectivo valor.

## Iniciando a classe ```ContactHelper {}```

### Utilizando o Sigleton Pattern

```dart
ContactHelper.internal();

static final ContactHelper _instance = ContactHelper.internal();

factory ContactHelper() => _instance;
```

_Para um melhor entendimento, mudei a ordem das linhas quanto ao arquivo original._

Aqui temos algo mais interessante, se você já leu algum livro sobre _Design Patterns_ deve ter visto algo sobre o **Singleton Pattern**, onde implementa um padrão bastante conhecido, onde só haverá uma única instância da classe, mesmo se você tentar isso:

```dart
db_one = new ContactHelper();
db_two = new Contact Helper();
```

As duas linhas de comando acima estarão referenciando a mesma classe, o mesmo banco de dados existirá, e nenhuma outra instância será criada.

Na primeira linha um contrutor privado é criado, então uma váriavel chamada ```_instance``` do tipo da classe ```ContactHelper``` recebe o construtor privado, e então um ```factory``` da classe ContactHelper executa o bloco de código no qual chama ```_instance``` que representa o mesmo conteúdo da classe antes instanciada a primeira vez, por isso sempre é referenciada a mesma instância do objeto.

[Outras formas de implementar o padrão singleton em Dart](https://stackoverflow.com/questions/54057958/comparing-ways-to-create-singletons-in-dart).

## Criando o banco de dados

Para criar o banco de dados precisamos vamos guardar um tipo ```Database``` que pertence ao plugin _sqflite_ em uma variável privada, chamada ```_db```.

A partir daqui devemos saber que maior parte senão todas as funções do plugin SQFlite executam de forma assíncrona, não vou entrar a fundo em funções assíncronas, isso é assunto para outra parte dessa wiki. Enfim vamos prosseguir com o código.

```dart
Future<Database> get db async {
    // Now the method to know if the database isn't null

    if (_db != null) {
      return _db; // If isn't null returns a _db registered on Database type
    } else {
      _db = await initDb(); // If null (not created), initiate a new database

      /* The initDb() is a asynchronous function, so have to be a Future object
      * to return */

      return _db;
    }
}
```

Acima declaramos uma condicional para testar se o banco de dados já foi criado anteriormente, como consequência, se houver sido criado então irá retornar o ```_db```(Database)`já existente, caso contrário irá executar a função ```initDb``` função no qual inicializará um novo ```_db```(Database), nos dois finais o retorno será o ```_db```, sendo o já existente ou o novo.

## Inicializando um novo banco de dados

Aqui vai mais uma função assíncrona que irá retornar um tipo ```Database``` futuro.

```dart
 Future<Database> initDb() async {

   final databasesPath = await getDatabasesPath();
   final path = join("databasesPath", "contacts.db");
}
```

Aqui temos a função raiz do nosso banco de dados, será aqui que o banco vai ser criado a primeira vez, primeiro declaramos o caminho do diretório no qual o banco de dados vai ser armazenado, pra isso é utilizado uma funcionalidade da biblioteca [path](https://pub.dartlang.org/packages/path) do Dart, e atribuímos esse caminho a uma variável:

```dart
final databasesPath = await getDatabasesPath();
```

Vale lembrar que esses processos que demandam um carregamento para obter o caminho de diretórios do aparelho, então essas funções são assíncronas, o ```await``` então espera que o ```getDatabasesPath()``` finalize para que atríbua o caminho a variável.

```
final path = join("databasesPath", "contacts.db");
```

Aqui juntamos o endereço do diretório com o arquivo ```contacts.db``` e atribuímos a essa variável.

```dart
return await openDatabase(path, version: 1,
        onCreate: (Database db, int newerVersion) async {
      // The SQL command to initiate

      await db.execute(
          "CREATE TABLE $contactTable($idCol INTEGER PRIMARY KEY, $nameCol TEXT, $emailCol TEXT, $phoneCol TEXT, $imgCol TEXT)");
    });
```

Agora que já temos o diretório com o arquivo, podemos manipula-lo com os comandos SQL, e como retorno da função, vamos abrir o banco de dados, utilizamos a função ```openDatabase```(sqflite) passando o arquivo do banco juntamente com o caminho(```path```) e a versão do banco(parâmetro requerido por openDatabase) e então mais um parâmetro especificando qual comando será executado no ```onCreate```.

Para executar a inicialização do novo banco de dados, referenciamos o ```db.execute``` e como parâmetro o comando SQL:

```"CREATE TABLE $contactTable($idCol INTEGER PRIMARY KEY, $nameCol TEXT, $emailCol TEXT, $phoneCol TEXT, $imgCol TEXT)");```

E isso tudo retorna como para dentro da variável ```_db``` declarada no escopo ```if``` e ```else``` para verificação da existência do banco.










