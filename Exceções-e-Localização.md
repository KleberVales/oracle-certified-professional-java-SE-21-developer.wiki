## Understanding Exceptions

### 📌 Compreendendo Exceções

#### 🔹 O que são Exceções?

Uma **exceção** é um evento que interrompe o fluxo normal da execução de um programa. Pode ocorrer por erro de programação ou fatores externos (como falha de conexão com a internet).

---

#### 🔹 Hierarquia das Exceções

```
Throwable
├── Error
│ ├── OutOfMemoryError
│ └── StackOverflowError
└── Exception
├── IOException
├── SQLException
└── RuntimeException
├── NullPointerException
├── IndexOutOfBoundsException
└── IllegalArgumentException
```

---

#### 🔹 Regras Importantes

##### 🔸 `throw` vs `throws`

- `throw`: usado dentro do corpo do método para **lançar** uma exceção.  
- `throws`: usado na **assinatura do método** para **declarar** que ele pode lançar uma exceção.

```java
void metodo() throws IOException {
    throw new IOException("Erro!");
}
```
##### 🔸 Regra do handle or declare (Tratar ou Declarar) Se um método pode lançar uma checked exception, você deve:

- Envolver o código em um bloco try-catch, ou
- Declarar o possível lançamento na assinatura com throws.


## Reconhecendo classes de exceção

### ⚠️ Principais Unchecked Exceptions

| Exceção                         | Descrição                                                                 |
|---------------------------------|---------------------------------------------------------------------------|
| `ArithmeticException`           | Lançada quando o código tenta dividir por zero.                           |
| `ArrayIndexOutOfBoundsException`| Lançada quando o código acessa um índice inválido de um array.            |
| `ClassCastException`            | Lançada ao tentar fazer cast de um objeto para uma classe incompatível.   |
| `NullPointerException`          | Lançada quando há uma referência `null` onde se espera um objeto.         |
| `IllegalArgumentException`      | Lançada quando um argumento ilegal ou inadequado é passado para um método.|
| `NumberFormatException`         | Lançada quando se tenta converter String para o tipo numérico.            |

### 📘 Principais Checked Exceptions

| Exceção                         | Descrição                                                                 |
|---------------------------------|---------------------------------------------------------------------------|
| `FileNotFoundException`         | Subclasse de `IOException`. Lançada quando o código tenta acessar um arquivo que não existe. |
| `IOException`                   | Lançada quando ocorre um problema ao ler ou escrever arquivos.            |
| `NotSerializableException`      | Subclasse de `IOException`. Lançada ao tentar (de)serializar uma classe que não implementa `Serializable`. |
| `ParseException`                | Indica um problema ao fazer o parsing (análise) de uma entrada.           |

## 💥 Principais Errors em Java

| Error                          | Descrição                                                                                  |
|-------------------------------|---------------------------------------------------------------------------------------------|
| `ExceptionInInitializerError` | Lançado quando um inicializador `static` lança uma exceção e não a trata.                  |
| `StackOverflowError`          | Lançado quando um método chama a si mesmo muitas vezes (recursão infinita).                |
| `NoClassDefFoundError`        | Lançado quando uma classe usada está disponível na compilação, mas não é encontrada em tempo de execução. |




## Lidando com exceções
Try catch ou try finally ou try catch finally

## Automating Resource Management

### 🧠 Como funciona o try-with-resources?
Antes do Java 7, era necessário usar blocos try-catch-finally para garantir o fechamento de recursos, o que tornava o código mais verboso e propenso a erros. Com o try-with-resources, o Java fecha automaticamente os recursos ao final do bloco try, mesmo que uma exceção ocorra.

### ✅ Exemplo com try-with-resources:
```
try (BufferedReader br = new BufferedReader(new FileReader("arquivo.txt"))) {
    String linha = br.readLine();
    System.out.println(linha);
} catch (IOException e) {
    e.printStackTrace();
}
```
## Formatting Values

Em Java, o gerenciamento de data e hora é feito principalmente através da API java.time, introduzida no Java 8. Ela substitui as antigas classes Date, Calendar e SimpleDateFormat, oferecendo uma abordagem mais moderna, segura e intuitiva.

### 📅 Principais classes da API java.time

Classe            |     Descrição
--                |             --
LocalDate         | Representa apenas a data (ano, mês, dia), sem hora ou fuso horário.
LocalTime         | Representa apenas a hora (hora, minuto, segundo, nanos), sem data.
LocalDateTime     | Combina data e hora, mas sem fuso horário.
ZonedDateTime     | Data e hora com fuso horário.
Instant           | Representa um ponto exato no tempo (timestamp UTC).
DateTimeFormatter | Usado para formatar e analisar datas e horas.

## Supporting Internationalization and Localization

Suporte à Internacionalização e Localização Muitas aplicações precisam funcionar em diferentes países e com diferentes idiomas. Por exemplo, considere a frase: “The zoo is holding a special event on 4/1/25 to look at animal behaviors.” Quando será o evento? Nos Estados Unidos, isso significa 1º de abril. No entanto, um leitor britânico interpretaria como 4 de janeiro. Esse leitor britânico também poderia se perguntar por que escrevemos “behaviors” em vez de “behaviours”.

Se estamos criando um site ou programa que será utilizado em vários países, precisamos usar o idioma e o formato corretos.

* Internacionalização (i18n) é o processo de projetar seu programa para que ele possa ser adaptado. Isso envolve colocar textos em arquivos de propriedades e garantir o uso dos formatadores de dados apropriados.

* Localização (l10n) significa oferecer suporte a múltiplos locais (locales) ou regiões geográficas. Um locale pode ser pensado como uma combinação de idioma e país. A localização inclui traduzir textos para diferentes idiomas, bem como exibir datas e números no formato correto para aquele local.

A classe Locale está no pacote java.util. A primeira coisa útil que podemos fazer é descobrir o locale atual do usuário. Tente rodar o seguinte código no seu computador:

```java
Locale locale = Locale.getDefault();
System.out.println(locale);
```

Quando executamos esse código, ele imprime en_US. Isso pode ser diferente no seu caso. Essa saída padrão nos diz que o computador está usando o idioma inglês e está nos Estados Unidos.

Escolhendo um Locale Como desenvolvedor, você frequentemente precisa escrever código que selecione um locale diferente do padrão. Existem três formas comuns de fazer isso:

### 1️⃣ Usando constantes da classe Locale
A classe Locale possui constantes integradas para alguns locais comuns:

```java
System.out.println(Locale.GERMAN);  // de
System.out.println(Locale.GERMANY); // de_DE
```
* A primeira linha seleciona o idioma alemão, que é falado em vários países (como Áustria de_AT e Liechtenstein de_LI).
* A segunda linha seleciona o idioma alemão e o país Alemanha (de_DE). Esses exemplos parecem semelhantes, mas não são iguais — apenas o segundo inclui o código do país.

### 2️⃣ Usando o método de fábrica Locale.of()
Você pode passar apenas o idioma ou idioma + país:

```java
System.out.println(Locale.of("fr"));       // fr
System.out.println(Locale.of("hi", "IN")); // hi_IN
```
* O primeiro exemplo representa o idioma francês.
* O segundo representa hindi na Índia.

💡 Observação: Você não precisa decorar os códigos. O Java permite criar um Locale com códigos inválidos como xx_XX, mas esses locais não corresponderão a nenhum existente, e o programa não se comportará como esperado.

### 3️⃣ Usando o padrão de projeto Builder (Locale.Builder)

```java
Locale l1 = new Locale.Builder()
.setLanguage("en")
.setRegion("US")
.build();

Locale l2 = new Locale.Builder()
.setRegion("US")
.setLanguage("en")
.build();
```



## Carregando propriedades com pacotes de recursos

### 🧳 O que é um Resource Bundle?
Um Resource Bundle é um conjunto de recursos de texto (geralmente mensagens da interface) associado a um locale específico (idioma e país). Ele permite que o mesmo programa seja executado em diferentes idiomas sem alterar o código-fonte.

* Arquivo .properties com pares chave=valor
* Um arquivo por idioma/região (por exemplo: mensagens_en_US.properties, mensagens_fr_FR.properties)

### 🌍 Por que usar?

Suponha que seu programa mostre a mensagem:

```java
System.out.println("Welcome to the zoo!");
```

Se quiser que essa mensagem apareça em português, francês ou alemão, em vez de escrever condições no código, você externaliza a mensagem para um arquivo .properties e o Java escolhe o idioma adequado automaticamente, com base no Locale.

### 🛠️ Como funciona na prática

1. Criar os arquivos .properties
mensagens_en_US.properties

```java
greeting=Welcome to the zoo!
```
mensagens_pt_BR.properties

```java
greeting=Bem-vindo ao zoológico!
```

2. Carregar o ResourceBundle no código Java

```java
import java.util.*;

public class ZooApp {
    public static void main(String[] args) {
        Locale locale = new Locale("pt", "BR");
        ResourceBundle bundle = ResourceBundle.getBundle("mensagens", locale);
        System.out.println(bundle.getString("greeting"));
    }
}
```

### 🔍 Como o Java decide qual arquivo usar?

1. Ele segue uma ordem de prioridade para encontrar o bundle mais específico possível:
2. Idioma + País (ex: Zoo_fr_FR.properties)
3. Somente Idioma (ex: Zoo_fr.properties)
4. Locale Padrão - Idioma + País (ex: Zoo_en_US.properties)
5. Locale Padrão - Somente Idioma (ex: Zoo_en.properties)
6. Sem locale nenhum — arquivo genérico (ex: Zoo.properties)
7. Se nada for encontrado: 💥 lança uma exceção MissingResourceException

#### 🧠 Regra de Ouro (para memorizar para a prova)
Procura primeiro o locale solicitado, depois o locale padrão

* Em cada um, tenta:
* Idioma + País
* Só o Idioma
* Por fim, usa o bundle genérico se houver

### Selecionando valores de pacote de recursos
Depois que o Java encontra o resource bundle mais específico com base no Locale solicitado, ele só procura as chaves dentro daquela hierarquia de arquivos — e não volta para o locale padrão, mesmo que outras traduções estejam lá.


