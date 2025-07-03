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
### De parametro
### De referência
### Estatica

## Escopo de variáveis
## Destruindo o objeto