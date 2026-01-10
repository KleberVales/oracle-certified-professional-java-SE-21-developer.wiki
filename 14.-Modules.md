## Introdução

Projetos Java costumam ter centenas ou milhares de classes, organizadas em pacotes e depois empacotadas em arquivos .jar.

Um .jar nada mais é do que um arquivo zipado com extensão .jar, que contém código compilado, metadados e, às vezes, recursos como imagens ou arquivos de configuração.

* O problema do “JAR hell”

Aplicações modernas não usam só código que você escreveu, mas também bibliotecas externas (Como o JUnit ou o Framework Spring) — muitas delas de código aberto (open source), como:

Essas bibliotecas vêm em .jar e podem depender de outras bibliotecas também em .jar. Isso cria uma cadeia complexa de dependências com versões mínimas e compatibilidades — o famoso "JAR Hell": Carregamento da versão errada de uma classe, ClassNotFoundException em tempo de execução.

* Solução: Sistema de Módulos do Java (JPMS)

A partir do Java 9, foi introduzido o Java Platform Module System (JPMS) para organizar e isolar melhor os pacotes. Ele permite agrupar pacotes relacionados em módulos, que são mais controláveis que um simples .jar.

Um módulo:

Define quais pacotes ele exporta (os públicos)\
Pode declarar dependências de outros módulos\
É descrito com um arquivo especial chamado module-info.java

## Criando e executando um programa modular

```lua
.
├─ feeding/
│  ├─ module-info.java
│  └─ zoo/animal/feeding/Task.java
├─ mods/   <-- (será criado para guardar o .jar)
```

#### 🧪 Conteúdo dos arquivos

- 📄 feeding/module-info.java
```java
module zoo.animal.feeding {
}
```

- 📄 feeding/zoo/animal/feeding/Task.java
```java
package zoo.animal.feeding;

public class Task {
    public static void main(String[] args) {
        System.out.println("All fed!");
    }
}

```

#### 🧱 Passo a passo no terminal (cmd/bash/powershell)

1. Compilar:

```bash
javac -d feeding feeding/module-info.java feeding/zoo/animal/feeding/Task.java
```

2. Executar sem empacotar:

```bash
java -p feeding -m zoo.animal.feeding/zoo.animal.feeding.Task
```

3. Empacotar em JAR:

```bash
jar -cvf mods/zoo.animal.feeding.jar -C feeding .
```

4. Executar via JAR:

```bash
java -p mods -m zoo.animal.feeding/zoo.animal.feeding.Task
```
## Módulos múltiplos

Adicionando módulos ao nosso programa modular. O módulo zoo.animal.feeding vai ser a base para os outros módulos
Ele vai fornecer funcionalidades (como a classe Task).

Os outros módulos serão:
- zoo.animal.care
- zoo.animal.talks
- zoo.staff

### Passo a passo para incluir os outros módulos

Para que um módulo possa usar o código dentro de zoo.animal.feeding, ele precisa fazer duas coisas:

1. O módulo zoo.animal.feeding precisa exportar o pacote:

```java
// feeding/module-info.java
module zoo.animal.feeding {
    exports zoo.animal.feeding;
}
```

2. Os módulos consumidores precisam declarar que dependem dele:

```java
// care/module-info.java
module zoo.animal.care {
    requires zoo.animal.feeding;
    exports zoo.animal.care.medical;
}

// talks/module-info.java
module zoo.animal.talks {
    requires zoo.animal.feeding;
    requires zoo.animal.care;
    exports zoo.animal.talks.content;
    exports zoo.animal.talks.media;
    exports zoo.animal.talks.schedule;
}

// staff/module-info.java
module zoo.staff {
    requires zoo.animal.feeding;
    requires zoo.animal.care;
    requires zoo.animal.talks;
}
```

### Classes dos módulos

Depois de criar as dependencias dentro dos módulos, vamos criar as classes de cada módulo

#### zoo.animal.care

<img width="831" height="447" alt="care" src="https://github.com/user-attachments/assets/69e51291-cbf6-4f41-849d-9aadf6ef7dda" />


```java
// HippoBirthday.java
package zoo.animal.care.details;
import zoo.animal.feeding.*;
public class HippoBirthday {
     private Task task;
} 
```

```java
// Diet.java
package zoo.animal.care.medical;
public class Diet { }
```

```java
module zoo.animal.care {
exports zoo.animal.care.medical;
requires zoo.animal.feeding;
}
```

#### zoo.animal.talks
<img width="838" height="466" alt="tasks" src="https://github.com/user-attachments/assets/e48f017d-2bef-4f8e-99f7-7ffa02fdea45" />



```java
// ElephantScript.java
package zoo.animal.talks.content;
public class ElephantScript { }
```
```java
// SeaLionScript.java
package zoo.animal.talks.content;
public class SeaLionScript { }
```
```java
// Announcement.java
package zoo.animal.talks.media;
public class Announcement {
    public static void main(String[] args) {
        System.out.println("We will be having talks");
   } 
}
```

```java
// Signage.java
package zoo.animal.talks.media;
public class Signage { }
```
```java
// Weekday.java
package zoo.animal.talks.schedule;
public class Weekday { }
```
```java
// Weekend.java
package zoo.animal.talks.schedule;
public class Weekend {}
```

- module-info.java
```java
module zoo.animal.talks {
exports zoo.animal.talks.content;
exports zoo.animal.talks.media;
exports zoo.animal.talks.schedule;

requires zoo.animal.feeding;
requires zoo.animal.care;
}
```



## Mergulhando na Declaração do Módulo

* 📦 Diretivas comuns

Diretiva | Descrição
-- | --
requires | Indica dependência de outro módulo.
exports | Torna um pacote visível para outros módulos.
opens | Permite reflexão em tempo de execução.
uses | Declara que o módulo consome um serviço.
provides ... with | Informa que o módulo oferece uma implementação para um serviço.

## Criando um serviço

um serviço em Java (especialmente dentro de um sistema modular como o Java Platform Module System) representa uma abstração funcional composta por três elementos principais:

### 🧱 Componentes de um serviço

| Elemento | Função
| -- | --
| Interface | Define o contrato — os métodos que o serviço oferece
| Classes referenciadas | Tipos auxiliares usados pela interface (como modelos, exceções, etc.)
| Mecanismo de descoberta | Permite localizar implementações da interface (via ServiceLoader)

- ⚠️ As implementações concretas da interface não fazem parte do serviço em si — elas são externas e podem ser carregadas dinamicamente.

### Exemplo pratico

Vamos criar uma aplicação de turismo com quatro módulos. Dois deles compõem o serviço:

- zoo.tours.api → contém a interface do serviço
- zoo.tours.reservations → contém a lógica de descoberta das implementações

Esses dois módulos juntos formam o serviço, pois definem o que ele oferece e como encontrá-lo — mas não incluem as implementações que realmente executam o serviço.

<img width="906" height="407" alt="foto 2" src="https://github.com/user-attachments/assets/c421b1fc-f4e2-47df-9ef4-da469f15e5d4" />

#### Passo a passo

1. Declarando a interface do provedor de serviços

```java
// Souvenir.java
package zoo.tours.api;
public record Souvenir(String description) { }

```

```java
// Tour.java
package zoo.tours.api;
public interface Tour {
   String name();
   int length();
   Souvenir getSouvenir();
}
```

```java
// module-info.java
module zoo.tours.api {
    exports zoo.tours.api;
}
```

- Compilando os arquivos acima:

```bash

javac -d serviceProviderInterfaceModule
serviceProviderInterfaceModule/zoo/tours/api/*.java
serviceProviderInterfaceModule/module-info.java

jar -cvf mods/zoo.tours.api.jar -C
serviceProviderInterfaceModule/ .

```
2. Criando um Service Locator

```java

// TourFinder.java
package zoo.tours.reservations;

import java.util.*;
import zoo.tours.api.*;

public class TourFinder {
public static Tour findSingleTour() {
     ServiceLoader<Tour> loader =
     ServiceLoader.load(Tour.class);
     for (Tour tour : loader)
         return tour;
     return null;
}

public static List<Tour> findAllTours() {
       List<Tour> tours = new ArrayList<>();
       ServiceLoader<Tour> loader =
       ServiceLoader.load(Tour.class);

       for (Tour tour : loader)
          tours.add(tour);
       return tours;
    }
  }
}

```

```java

// module-info.java
module zoo.tours.reservations {
     exports zoo.tours.reservations;
     requires zoo.tours.api;
     uses zoo.tours.api.Tour;
}

```

- Compilando:

```bash

javac -p mods -d serviceLocatorModule
serviceLocatorModule/zoo/tours/reservations/*.java
serviceLocatorModule/module-info.java

jar -cvf mods/zoo.tours.reservations.jar -C
serviceLocatorModule/ .

```

3. Invoncando um Consumer

```java

// Tourist.java
package zoo.visitor;

import java.util.*;
import zoo.tours.api.*;
import zoo.tours.reservations.*;

public class Tourist {

    public static void main(String[] args) {

    Tour tour = TourFinder.findSingleTour();
    System.out.println("Single tour: " + tour);
    List<Tour> tours = TourFinder.findAllTours();
    System.out.println("# tours: " + tours.size());

  }
}

```

```java

// module-info.java
module zoo.visitor {
   requires zoo.tours.api;
   requires zoo.tours.reservations;
}

```

- Compilando

```bash

javac -p mods -d consumerModule
consumerModule/zoo/visitor/*.java consumerModule/
module-info.java

jar -cvf mods/zoo.visitor.jar -C consumerModule/ .

java -p mods -m zoo.visitor/zoo.visitor.Tourist

```

4. Adicionando um Provedor de Serviços

```java

// TourImpl.java
package zoo.tours.agency;

import zoo.tours.api.*;

public class TourImpl implements Tour {

     public String name() {

         return "Behind the Scenes";

}

public int length() {

       return 120;

}

public Souvenir getSouvenir() {

      return new Souvenir("stuffed animal");

    }
}

```

```java

// module-info.java
module zoo.tours.agency {
     requires zoo.tours.api;
     provides zoo.tours.api.Tour with
     zoo.tours.agency.TourImpl;
}

```

- Compilando, empacotando e executando

```bash

javac -p mods -d serviceProviderModule
serviceProviderModule/zoo/tours/agency/*.java
serviceProviderModule/module-info.java

jar -cvf mods/zoo.tours.agency.jar -C
serviceProviderModule/ .

java -p mods -m zoo.visitor/zoo.visitor.Tourist

```





## Descobrindo Módulos

A modularização em Java permite dividir aplicações em partes coesas, chamadas de módulos, com controle explícito sobre visibilidade e dependências. Para trabalhar com módulos, é fundamental saber descobrir quais estão disponíveis no sistema.

* 📚 Fontes de módulos

Os módulos podem vir de:

1. JDK (módulos da plataforma) – Ex: java.base, java.sql, java.desktop\
2. Bibliotecas externas modularizadas\
3. Seus próprios módulos do projeto

* 🛠️ Descobrindo módulos disponíveis

1. Listando os módulos da JDK
```bash
java --list-modules
```

2. Investigando dependências do seu código
```bash
jdeps --module-path mods -s --module com.kleber.app
```

3. Visualizando dependências com jdeps

Você também pode analisar um .jar modular:
```bash
jdeps -s --module-path mods myapp.jar
```

Ou até criar um grafo com --dot-output (caso queira usar com ferramentas como Graphviz):
```bash
jdeps --module-path mods --dot-output graph myapp.jar
```


## Comparando Tipos de Módulos

Existem três tipos principais de módulos:

### 1. 📦 Named Modules (Módulos Nomeados)

Os **módulos nomeados** têm as seguintes características:

- Possuem obrigatoriamente um arquivo `module-info.java`
- Devem estar presentes no **module path** (e não no classpath)
- Controlam explicitamente:
  - ✅ O **nome do módulo**
  - 📦 Os **pacotes exportados** (`exports`)
  - 🔗 As **dependências** de outros módulos (`requires`)

📌 Exemplo:
```java
module com.kleber.zoo {
    exports com.kleber.zoo.animals;
    requires java.sql;
}
```

### 2. ⚙️ Automatic Modules (Módulos Automáticos)

Um módulo automático aparece no caminho do módulo, mas não contém um arquivo
module-info.java. É simplesmente um arquivo JAR comum que é colocado no caminho do módulo e é tratado como um módulo.

- ✅ Características dos Módulos Automáticos

Característica | Detalhes
-- | --
📁 Possui module-info.java? | ❌ Não
🧠 Reconhecido como módulo? | ✅ Sim, de forma automática
🧾 Nome do módulo | Derivado do nome do arquivo JAR (ex: commons.lang3.jar → commons.lang3)
📦 Pacotes exportados | ✅ Todos os pacotes são exportados automaticamente
🔐 Encapsulamento | ❌ Nenhum (todos os pacotes são públicos)
🧱 Pode ser required por outros? | ✅ Sim
✅ Útil para | Usar bibliotecas legadas em projetos modulares

### 3. 🧳 Unnamed Modules (Módulos Sem Nome)

Os **módulos sem nome** são utilizados quando você continua executando aplicações da forma tradicional (**sem modularizar**), ou seja, utilizando o **classpath**.

Um **Unnamed Module** representa todo o **código não modularizado**, ou seja, todos os arquivos `.class` e `.jar` carregados via **classpath** em vez de `module-path`.

---

#### ✅ Características dos Módulos Sem Nome

| Característica                         | Detalhes                                                           |
|----------------------------------------|--------------------------------------------------------------------|
| 🧾 Possui `module-info.java`?          | ❌ Não                                                              |
| 🧠 Reconhecido como módulo?            | ✅ Sim, mas como **módulo sem nome**                               |
| 🧾 Nome do módulo                      | ❌ Não possui nome                                                 |
| 📦 Pacotes exportados                 | ✅ Exporta **todos os pacotes** automaticamente (visíveis entre eles) |
| 🔐 Encapsulamento                      | ❌ Nenhum                                                          |
| 📌 Acesso a outros módulos             | ✅ Pode acessar **qualquer módulo nomeado ou automático**          |
| 🔄 Pode ser acessado por módulos nomeados? | ❌ **Não pode ser referenciado** por módulos nomeados         |

---

## Migrando um aplicativo

Nem todas as aplicações foram criadas com o Java Platform Module System (JPMS), especialmente as mais antigas. Muita gente ainda usa classpath tradicional. Mas se você quiser modernizar e modularizar, existem duas estratégias principais para fazer a transição.

### 🔁 Estratégias de Migração

#### 🔽 1. Migração Bottom-Up (de baixo para cima)

Quando usar: Você tem controle total dos JARs e bibliotecas (ou quase todos).

Passos:

1. Identifique o módulo mais baixo da hierarquia (sem dependências).
2. Adicione o module-info.java, exponha os pacotes com exports e adicione requires se necessário.
3. Mova esse JAR do classpath para o module path.
4. Os projetos que ainda não foram migrados ficam no classpath como unnamed modules.
5. Repita até o topo.
- Situação durante a migração:
  - Módulos nomeados embaixo (no module path)
  - Módulos sem nome (ainda não migrados) no classpath

#### 🔼 2. Migração Top-Down (de cima para baixo)

Quando usar: Você não tem controle sobre alguns JARs de bibliotecas ou outros times ainda não migraram.

Passos:
1. Coloque todos os JARs no module path, inclusive os que não têm module-info.java (se tornam automatic modules).
2. Comece migrando o módulo do topo (sua aplicação).
3. Crie o module-info.java e use requires com o nome automático dos outros módulos.
4. Vá descendo na hierarquia.
5. Situação durante a migração:

- Módulo do topo já é nomeado
- Dependências são módulos automáticos no module path
