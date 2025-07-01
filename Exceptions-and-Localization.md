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

--                |             --
LocalDate         | Representa apenas a data (ano, mês, dia), sem hora ou fuso horário.
LocalTime         | Representa apenas a hora (hora, minuto, segundo, nanos), sem data.
LocalDateTime     | Combina data e hora, mas sem fuso horário.
ZonedDateTime     | Data e hora com fuso horário.
Instant           | Representa um ponto exato no tempo (timestamp UTC).
DateTimeFormatter | Usado para formatar e analisar datas e horas.









## Supporting Internationalization and Localization
## Loading Properties with Resource Bundles