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

[Outras formas de implementar o padrão singleton](https://stackoverflow.com/questions/54057958/comparing-ways-to-create-singletons-in-dart).





