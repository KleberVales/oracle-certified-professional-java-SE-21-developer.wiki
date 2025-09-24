## 🔍 What is a Stream?

A Stream is divided into three parts: source, intermediate and terminals.

Exemplo:

```java
List<String> nomes = List.of("Ana", "Bruno", "Carlos", "Amanda");

        // 1. Criação da stream
        // 2. Operações intermediárias: filter e map
        // 3. Operação terminal: forEach
        nomes.stream()
             .filter(nome -> nome.startsWith("A"))        // intermediária 1
             .map(String::toUpperCase)                    // intermediária 2
             .forEach(System.out::println);               // terminal

```
---

### 🔄 Operações intermediárias (retornam uma Stream)

| Método        | Descrição                                    |
|---------------|----------------------------------------------|
| `filter()`    | Filtra elementos com base em uma condição    |
| `map()`       | Transforma elementos                         |
| `distinct()`  | Remove duplicatas                            |
| `sorted()`    | Ordena os elementos                          |
| `limit()`     | Limita a quantidade de elementos             |
| `skip()`      | Pula os primeiros N elementos                |
| `peek()`      | Executa uma ação em cada elemento            |

### ✅ Operações terminais (retornam resultado ou void)

| Método          | Descrição                                 |
|------------------|---------------------------------------------|
| `forEach()`      | Executa uma ação para cada elemento         |
| `collect()`      | Agrupa os elementos em uma coleção          |
| `count()`        | Conta os elementos                          |
| `anyMatch()`     | Verifica se **algum** elemento satisfaz     |
| `allMatch()`     | Verifica se **todos** satisfazem            |
| `noneMatch()`    | Verifica se **nenhum** satisfaz             |
| `findFirst()`    | Retorna o primeiro elemento                 |
| `findAny()`      | Retorna algum elemento                      |
| `reduce()`       | Reduz os elementos a um único valor         |
| `min()`/`max()`  | Retorna o menor ou maior elemento           |

---

## Return Optional
Em Streams, algumas operações terminais podem não retornar um valor diretamente, especialmente quando o resultado pode estar ausente. Nesses casos, o Java usa a classe Optional para evitar null.

### 🧠 O que é Optional?
Optional<T> é um contêiner que pode ou não conter um valor do tipo T.
Serve para evitar NullPointerException e tornar o código mais legível.

### 🛠️ Métodos que retornam Optional nas Streams:

Método | Tipo de retorno | Descrição
-- | -- | --
findFirst() | Optional<T> | Retorna o primeiro elemento da stream
findAny() | Optional<T> | Retorna algum elemento da stream
max() | Optional<T> | Retorna o maior valor, conforme um comparador
min() | Optional<T> | Retorna o menor valor, conforme um comparador
reduce() | Optional<T> | Combina os elementos da stream em um único valor

### 💡 Exemplo: uso de findFirst()

```java
import java.util.List;
import java.util.Optional;

public class OptionalComStream {
    public static void main(String[] args) {
        List<String> nomes = List.of("Carlos", "Ana", "Beatriz");

        Optional<String> primeiro = nomes.stream()
                                         .filter(nome -> nome.startsWith("Z"))
                                         .findFirst();

        // Verificando se existe valor
        if (primeiro.isPresent()) {
            System.out.println("Primeiro nome: " + primeiro.get());
        } else {
            System.out.println("Nenhum nome encontrado.");
        }
    }
}

```

## Working with Primitive Streams

O Java oferece versões especializadas de Stream para tipos primitivos para evitar o custo de autoboxing/unboxing com Integer, Double, etc.

Essas versões fazem parte do pacote java.util.stream:

Tipo de Stream | Tipo primitivo suportado
--           |        --
IntStream | int
LongStream | long
DoubleStream | double

```java
import java.util.stream.IntStream;

public class PrimitiveStreamExample {
    public static void main(String[] args) {
        IntStream.range(1, 5) // exclui o 5
                 .forEach(System.out::println);

        int sum = IntStream.of(1, 2, 3, 4)
                           .sum();
        System.out.println("Soma: " + sum);
    }
}

```

## Working with Advanced Stream Pipeline
Concepts

### Chaining Optionals
### Collecting Results
### Using Basic Collectors
### Collecting into Maps
### Grouping, Partitioning, and Mapping
### Teeing Collectors
### Using a Spliterator



