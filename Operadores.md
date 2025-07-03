## O que são os operadores
Operadores atuam juntamente com operandos para produzir resultados. Os operandos podem ser valores, literais ou variáveis. 

### Tipos de operadores

#### 🔧 1. Operadores Aritméticos
Usados para realizar operações matemáticas básicas:

| Operador | Significado | Exemplo | Resultado
| -- | -- | -- | --
| + | Soma | 3 + 2 | 5
| - | Subtração | 7 - 4 | 3
| * | Multiplicação | 5 * 2 | 10
| / | Divisão | 10 / 2 | 5
| % | Módulo | 10 % 3 | 1

#### 🔁 2. Operadores de Atribuição
Atribuem (ou atualizam) valores em variáveis:

| Operador | Equivalente a | Exemplo | Resultado
| -- | -- | -- | --
| = | Atribuição | x = 5 | x = 5
| += | Soma e atribui | x += 3 | x = x + 3
| -= | Subtrai e atribui | x -= 2 | x = x - 2
| *= | Multiplica | x *= 4 | x = x * 4
| /= | Divide e atribui | x /= 2 | x = x / 2
| %= | Módulo e atribui | x %= 3 | x = x % 3

#### 🔍 3. Operadores de Comparação (Relacionais)
Retornam com base em uma comparação:

| Operador | Descrição | Exemplo
| -- | -- | --
| == | Igualdade | x == y
| != | Diferença | x != y
| > | Maior que | x > y
| < | Menor que | x < y
| >= | Maior ou igual | x >= y
| <= | Menor ou igual | x <= y

#### 🤔 4. Operadores Lógicos
Usados com expressões booleanas:

| Operador | Nome | Exemplo | Resultado
| -- | -- | -- | --
| && | E lógico | true && false | false
| ` |   | ` | OU lógico | `true |   | false` | true
| ! | Negação | !true | false

#### 🔬 5. Operadores de Bits (Bitwise)
Manipulam bits diretamente (úteis em sistemas embarcados, flags etc.):

| Operador | Descrição | Exemplo
| -- | -- | --
| & | E bit a bit | 5 & 3 → 1
| ` | ` | OU bit a bit | `5 | 3 → 7`
| ^ | OU exclusivo (XOR) | 5 ^ 3 → 6
| ~ | Complemento | ~5 → -6
| << | Desloca bits à esquerda | 5 << 1 → 10
| >> | Desloca à direita | 5 >> 1 → 2
| >>> | Desloca à direita com zero fill | (para números negativos)

## Aplicando Operadores Unários

### ➕➖ Operadores Unários
Operam sobre um único operando

| Operador | Exemplo | Significado
| -- | -- | --
| + | +x | Valor positivo
| - | -x | Negativo de x
| ++ | x++/++x | Incremento (pós/pré)
| -- | x--/--x | Decremento (pós/pré)
| ! | !booleano | Inversão lógica (true → false)

## Trabalhando com operadores aritméticos binários

### 🧩 Tabela de operadores binários

| Operador | Nome técnico | O que faz | Exemplo | Resultado
| -- | -- | -- | -- | --
| & | E bit a bit (AND) | Retorna 1 se ambos bits forem 1 | x & y | 1
| ` | ` | OU bit a bit (OR) | Retorna 1 se ao menos um for 1 | `x | y` | 7
| ^ | OU exclusivo (XOR) | Retorna 1 se os bits forem diferentes | x ^ y | 6
| ~ | Complemento (NOT) | Inverte todos os bits | ~x | -6
| << | Deslocamento à esquerda | Move os bits e multiplica por 2ⁿ | x << 1 | 10
| >> | Deslocamento à direita | Divide por 2ⁿ (preserva sinal) | x >> 1 | 2
| >>> | Deslocamento à direita com zero-fill | Igual ao anterior, mas sempre insere 0 | x >>> 1 | depende

## Atribuindo Valores

### 🔁 2. Operadores de Atribuição
Atribuem (ou atualizam) valores em variáveis:

| Operador | Equivalente a | Exemplo | Resultado
| -- | -- | -- | --
| = | Atribuição | x = 5 | x = 5
| += | Soma e atribui | x += 3 | x = x + 3
| -= | Subtrai e atribui | x -= 2 | x = x - 2
| *= | Multiplica | x *= 4 | x = x * 4
| /= | Divide e atribui | x /= 2 | x = x / 2
| %= | Módulo e atribui | x %= 3 | x = x % 3

## Comparando Valores

### 🔄 Comparando tipos primitivos vs objetos

#### ✅ Primitivos (int, double, etc.)
Use os operadores normais (==, <, >...)

```java
int a = 10;
int b = 20;
System.out.println(a < b); // true
```
#### ⚠️ Objetos (String, Integer, etc.)
Use .equals() para comparar conteúdo, e == apenas para comparar referências (endereços de memória):

```java
String nome1 = new String("Kleber");
String nome2 = new String("Kleber");

System.out.println(nome1 == nome2);        // false (referências diferentes)
System.out.println(nome1.equals(nome2));   // true  (conteúdo igual)
```
#### 🧠 Dica de OCP:
* Comparar wrappers (Integer, Double) com == pode dar resultado inesperado por causa de autoboxing e caching
* Sempre use .equals() se quiser comparar valores reais de objetos
* Para null, sempre inverta a ordem: if ("texto".equals(str)) → evita NullPointerException

## Estrutura de decisão com o operador ternário

### 🎭 Operador Ternário
Substitui um if/else simples:

```java
int idade = 18;
String status = (idade >= 18) ? "Adulto" : "Menor";
```