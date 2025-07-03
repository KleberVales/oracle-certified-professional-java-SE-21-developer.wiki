## Ambiente de desenvolvimento
   O JDK é o kit basico para o desenvolvimento em java. Ele possui: javac, java, jar e javadoc.
   A estrutura de funcionamento do java:
  ```
                       .java
                          |
                        Javac
                          |
                        .class
                          |
      -----------------------------------------
      |                   |                   |
    JVM                  JVM                JVM

```

## Estrutura da classe

Um arquivo .java pode conter classes, interfaces, enums e records. Se houver várias classes no mesmo arquivo, apenas uma pode ser public, e ela deve ter o mesmo nome do arquivo.

Na parte superior do arquivo, vem a declaração do package, seguida pelas instruções de import.

Dentro da classe, estão os campos e métodos, também chamados de variáveis e funções. Esses são os membros da classe. Os membros estáticos pertencem à própria classe, enquanto os outros pertencem à instância (objeto).

O arquivo .java possui palavras reservadas como por exemplo: public class, static, int...

## Escrevendo o método main

O java possui alguns métodos especiais, como por exemplo, o método main e o método construtor. 

```java
public static void main(String[] args) {}
```

## Package e Imports

## ✅ Criando um Objeto

### Variável de instância 
NomeDaClasse var = new NomeDaClasse(); Nesse caso, o objeto é uma instância da classe, pertencente a um objeto específico.

### Variável estática 
static NomeDaClasse var = new NomeDaClasse(); Nesse caso, o objeto pertence à classe e é compartilhado por todas as instâncias.

## Tipos de dados

### 🔢 Tipos Primitivos (8 no total)
### 📦 Tipos Referenciados (ou Objetos)

## Variáveis

### Local
Funciona dentro do bloco em que foi declarada, no final do "}" a variável morre.

### De parametro
Igual a variável local, porem é declarada no parametro.

### De instância
Pertence ao objeto

### Estatica
Pertence a classe

## Escopo de variáveis

### 📚 Tipos de escopo em Java
Tipo de Variável | Onde é declarada | Escopo válido
-- | -- | --
🔹 Local | Dentro de métodos ou blocos {} | Apenas naquele bloco de código
🔹 De parâmetro | Nos parênteses de métodos/constructores | Dentro do corpo do método
🔹 De instância | Dentro da classe, fora dos métodos (sem static) | Acessível por objetos da classe
🔹 De classe (estática) | Dentro da classe, com static | Acessível por toda a classe (sem instância)

### 🛑 Regras Importantes
* Variáveis locais devem ser inicializadas antes do uso.
* Variáveis de bloco morrem ao final do bloco {}.
* Não é possível declarar duas variáveis com o mesmo nome no mesmo escopo.

Variáveis de instância e classe podem ter o mesmo nome de variáveis locais; o uso de this e NomeDaClasse.variavel ajuda a evitar ambiguidade.

## Destruindo o objeto

### Como o objeto é “elegível para destruição”?

- Um objeto é considerado elegível para GC quando:
  - Nenhuma variável mais aponta pra ele, ou
  - Você reatribui a referência para outro objeto

- O Garbage Collector vai destruir “quando quiser”
  - Você não escolhe quando o GC vai agir
  - Pode solicitar com System.gc(), mas não há garantia de execução imediata
