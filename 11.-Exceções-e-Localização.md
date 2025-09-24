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
## Formatação de dados para exibição

### Formatando números

NumberFormat é uma classe abstrata usada para a formatação de números. Ela é estendida por duas classes concretas: DecimalFormat e CompactNumberFormat.

* NumberFormat: possui dois métodos comumente usados.

```java
public final String format(double number)  
public final String format(long number)
```
* DecimalFormat: 

| Símbolo | Significado | Exemplo
| -- | -- | --
| # | Omitir a posição se não houver dígito | $2.2
| 0 | Preencher com zero se não houver dígito | $002.20

* CompactNumberFormat: Essa classe permite formatar números grandes de forma compacta, como:

  - 1000 → "1K" (estilo curto)
  - 1000 → "1 mil" (estilo longo)

### Formatando datas e horas

O Java fornece uma classe chamada DateTimeFormatter para exibir formatos padrão.

```java
LocalDate date = LocalDate.of(2025, Month.OCTOBER, 20);
LocalTime time = LocalTime.of(11, 12, 34);
LocalDateTime dt = LocalDateTime.of(date, time);

System.out.println(date.format(DateTimeFormatter.ISO_LOCAL_DATE));
System.out.println(time.format(DateTimeFormatter.ISO_LOCAL_TIME));
System.out.println(dt.format(DateTimeFormatter.ISO_LOCAL_DATE_TIME));
```
#### Personalizando o Formato de Data/Hora

O DateTimeFormatter permite criar um formato personalizado usando uma String de padrão de formatação.

```java

var f = DateTimeFormatter.ofPattern("MMMM dd, yyyy 'at' hh:mm");
System.out.println(dt.format(f)); // October 20, 2025 at 11:12

```

#### Símbolos comuns de data/hora

| Símbolo | Significado | Exemplos
| -- | -- | --
| y | Ano | 25, 2025
| M | Mês | 1, 01, Jan, January
| d | Dia do mês | 5, 05
| H | Hora no formato 24h | 15
| h | Hora no formato 12h | 9, 09
| m | Minuto | 45
| s | Segundo | 52
| a | Período (a.m./p.m.) | AM, PM
| z | Nome do fuso horário | Eastern Standard Time, EST
| Z | Deslocamento do fuso horário | -0400

#### Símbolos Suportados para Tipos de Data/Hora

A tabela abaixo mostra quais símbolos de formatação são compatíveis com cada tipo da API de data/hora do Java:

| Símbolo | LocalDate | LocalTime | LocalDateTime | ZonedDateTime
| -- | -- | -- | -- | --
| y (Ano) | ✅ |   | ✅ | ✅
| M (Mês) | ✅ |   | ✅ | ✅
| d (Dia) | ✅ |   | ✅ | ✅
| h (Hora 12h) |   | ✅ | ✅ | ✅
| m (Minuto) |   | ✅ | ✅ | ✅
| s (Segundo) |   | ✅ | ✅ | ✅
| a (AM/PM) |   | ✅ | ✅ | ✅
| z (Nome do Fuso Horário) |   |   |   | ✅
| Z (Deslocamento do Fuso Horário) |   |   |   | ✅


## Suporte à Internacionalização e Localização

localization utiliza a classe Locale, enquanto internationalization é o processo de preparação do sistema para suportar múltiplos idiomas e formatos — ou seja, elas são complementares, mas não a mesma coisa.

A classe Locale que está no pacote java.util é usada para selecionar idioma e país, adaptar a formatação de datas e formatar números e moedas.

### 🌐 Como selecionar idioma e país com Locale
#### ✅ Usando Locale.of(language)
```java
Locale idioma = Locale.of("pt");
System.out.println(idioma); // pt
```

#### ✅ Usando Locale.of(language, country)
```java
Locale brasil = Locale.of("pt", "BR");
System.out.println(brasil); // pt_BR
```

#### 🛠️ Outras formas válidas
- 🔸 Usando constantes prontas
```java
Locale.US         // en_US
Locale.FRANCE     // fr_FR
Locale.JAPAN      // ja_JP
```

- 🔸 Usando o Locale.Builder (mais flexível)
```java
Locale locale = new Locale.Builder()
    .setLanguage("es")
    .setRegion("CO")
    .build(); // es_CO
```

#### ⚠️ Regras de formatação

| Parte | Regra | Exemplo
| -- | -- | --
| Idioma | Sempre em minúsculas | pt, en, fr
| País | Sempre em maiúsculas | BR, US, FR
| Separador | Usado sublinhado _ | pt_BR, en_US

### Adaptar a formatação de datas

A classe Locale nao formata diretamente, mas é usada em conjunto com a classe DateTimeFormatter que possui métodos como:

- ofLocalizedDate(FormatStyle style)
- ofLocalizedTime(FormatStyle style)
- ofLocalizedDateTime(FormatStyle dateStyle, FormatStyle timeStyle)

Esses métodos criam formatadores baseados no estilo (FULL, LONG, MEDIUM, SHORT) e na localidade (Locale) que você definir.
Depois, você aplica o Locale com .withLocale(...) para adaptar o idioma e o formato cultural.

```java
LocalDate data = LocalDate.of(2025, 10, 20);

        DateTimeFormatter formatoBR = DateTimeFormatter
            .ofLocalizedDate(FormatStyle.FULL)
            .withLocale(new Locale("pt", "BR"));
```

### Formatar números e moedas

A classe Locale não formata diretamente, mas ela é usada em conjunto com outras classes como NumberFormat e Currency para adaptar a formatação de números e moedas ao idioma e país desejado.

#### 🛠️ Usando NumberFormat.getCurrencyInstance(Locale)

```java
Locale brasil = new Locale("pt", "BR");
NumberFormat formatoMoeda = NumberFormat.getCurrencyInstance(brasil);

double valor = 1234.56;
System.out.println(formatoMoeda.format(valor)); // R$ 1.234,56

```

#### 🔢 Formatando números genéricos
```java
Locale alemanha = Locale.GERMANY;
NumberFormat formatoNumero = NumberFormat.getNumberInstance(alemanha);

double numero = 1234567.89;
System.out.println(formatoNumero.format(numero)); // 1.234.567,89
```

## Carregando propriedades com pacotes de recursos

Até agora, mantivemos todas as strings de texto exibidas aos usuários como parte do programa, dentro das classes que as utilizam. A localização exige que essas strings sejam externalizadas para outro lugar.

Um resource bundle (pacote de recursos) contém os objetos específicos de uma localidade que serão usados por um programa. Ele funciona como um mapa de chave/valor. O resource bundle é normalmente armazenado em um arquivo .properties, que é um arquivo de texto com pares chave/valor em um formato específico.

### Exemplo prático:

#### Criando um Resource Bundle

1. Criando dois arquivos .properties

- Zoo_en.properties
```properties
hello=Hello
open=The zoo is open
```

- Zoo_fr.properties
```properties
hello=Bonjour
open=Le zoo est ouvert
```

Esses arquivos representam os textos localizados (traduzidos) para cada idioma, com base no idioma e país.

2. Criar um método Java que utiliza os arquivos de ResourceBundle com Locale:

```java
public static void printWelcomeMessage(Locale locale) {
    var rb = ResourceBundle.getBundle("Zoo", locale);
    System.out.println(rb.getString("hello") + ", " + rb.getString("open"));
}
```

3. Criar o método main() para testar com os locais en-US e fr-FR:

```java
public static void main(String[] args) {
    var us = Locale.of("en", "US");
    var france = Locale.of("fr", "FR");
    printWelcomeMessage(us);     // Saída esperada: Hello, The zoo is open
    printWelcomeMessage(france); // Saída esperada: Bonjour, Le zoo est ouvert
}
```

#### Escolhendo um Resource Bundle

🔸 1. Entendimento da lógica de fallback do Java

Quando você chama:

```java
ResourceBundle.getBundle("Zoo", Locale.of("fr", "FR"));
```

O Java vai procurar os arquivos nesta ordem:

| Ordem | Arquivo procurado | Motivo
| -- | -- | --
| 1 | Zoo_fr_FR.properties | Idioma + país solicitado
| 2 | Zoo_fr.properties | Idioma solicitado, sem país
| 3 | Zoo_en_US.properties | Idioma + país padrão (default locale)
| 4 | Zoo_en.properties | Idioma padrão, sem país
| 5 | Zoo.properties | Arquivo genérico sem locale
| 6 | Lança MissingResourceException | Se nenhum dos anteriores for encontrado

Isso explica por que o nome dos arquivos é importante e como você pode ter um comportamento padrão caso não haja uma tradução específica.

#### Selecionando valores do Resource Bundle

Um complemento ao tópico anterior. Uma vez que o bundle base já foi escolhido, como as chaves sao selecionadas dentro da hierarquia dos arquivos.

🔹 1. Hierarquia de busca por chave (key)

Uma vez que o Java escolhe o resource bundle base (ex: Zoo_en_CA.properties), ele só busca as chaves nessa hierarquia:

```java
Zoo_en_CA.properties → Zoo_en.properties → Zoo.properties
```

Ele não busca na hierarquia da default locale (en_US, por exemplo), a menos que nenhum bundle da localidade solicitada exista.

🔸 Exemplo prático:

Se você solicita o bundle com:

```java
Locale.of("en", "CA")
```

E os arquivos são:

- Zoo_en_CA.properties (encontrado — torna-se o base)
- Zoo_en.properties
- Zoo.properties
- Zoo_en_US.properties (ignorado)

Se uma chave não for encontrada em en_CA, ele sobe até en, e depois até o genérico Zoo.properties, mas nunca vai buscar no bundle do locale padrão (en_US).

#### Formatando mensagens

Alem da classe ResourceBundle é possivel usar a classe MessageFormat para personalizar strings obtidas de arquivos .properties substituindo marcadores como {0}, {1} etc., por valores em tempo de execução.

1. Marcadores dinâmicos em strings
- Dentro de um arquivo de ResourceBundle, você pode usar placeholders como:

```properties
helloGreeting=Hello, {0} and {1}
```
2. Uso da classe MessageFormat
- O MessageFormat é responsável por substituir os {0}, {1}, etc., por valores reais:

```java
String greeting = rb.getString("helloGreeting");
System.out.print(MessageFormat.format(greeting, "Tammy", "Henry"));
```

#### Usando a classe Properties

Ao trabalhar com a classe ResourceBundle, você também pode encontrar
a classe Properties. Ela funciona como a classe HashMap , exceto que usa
valores String para as chaves e valores. Vamos criar uma e definir alguns
valores.

```java
import java.util.Properties;

public class ZooOptions {

public static void main(String[] args) {
    var props = new Properties();
    props.setProperty("name", "Our zoo");
    props.setProperty("open", "10am");
  }
}
```
