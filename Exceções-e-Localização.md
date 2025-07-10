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


