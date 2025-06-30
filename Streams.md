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

## ✅ Características principais

- **Lazy**: as operações intermediárias são avaliadas apenas quando uma operação terminal é invocada.
- **Imutável**: não altera a fonte original dos dados.
- **Possui pipeline**: permite encadear múltiplas operações.
- **Pode ser sequencial ou paralela**.

---

## 🛠 Métodos comuns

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

## 📦 Exemplo básico

```java
List<String> names = List.of("Ana", "Bruno", "Carlos", "Ana");

names.stream()
     .filter(name -> name.startsWith("A"))
     .distinct()
     .sorted()
     .forEach(System.out::println);
