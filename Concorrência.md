## Concorrência

| Conceito | Definição | Objetivo principal
| -- | -- | --
| Concorrência | Tarefas que disputam recursos e são intercaladas no tempo | Gerenciar múltiplas tarefas
Paralelismo | Tarefas que executam ao mesmo tempo, em núcleos diferentes | Acelerar o processamento

## Introdução a Thread

* Uma thread é a menor unidade de execução que pode ser escalonada pelo sistema operacional.
* Um processo é um grupo de threads associadas que são executadas no mesmo ambiente compartilhado.
* Por ambiente compartilhado, queremos dizer que as threads no mesmo processo compartilham o mesmo espaço de memória e podem se comunicar diretamente entre si.
* Uma tarefa é uma unidade única de trabalho executada por uma thread.
* Uma thread pode concluir várias tarefas independentes, mas apenas uma tarefa por vez.

### Comparando com Threads Virtuais

Threads de plataforma são frequentemente ineficientes. São como ter um mordomo pessoal que fica por perto caso você precise de algo.
Threads Virtuais são mais uteis em varios casos. Seria como um garçom em um restaurante

### Compreendendo a Concorrência de Threads

Um escalonador de threads determina quais threads devem estar em execução no momento. Por exemplo, um escalonador de threads pode empregar um escalonamento round-robin no qual cada thread disponível recebe um número igual de ciclos de CPU para executar, com threads visitadas em ordem circular. 

Quando o tempo alocado para uma thread se esgota, mas ela não finalizou o processamento, ocorre uma troca de contexto. Uma troca de contexto é o processo de armazenar o estado atual de uma thread e, posteriormente, restaurar o estado da thread para continuar a execução.  

Como a troca de contexto tem um custo devido à perda de tempo e à necessidade de recarregar o estado de uma thread, escalonadores de threads inteligentes fazem o melhor para minimizar o número de trocas de contexto, mantendo a aplicação funcionando sem problemas. Finalmente, uma thread pode interromper ou substituir outra thread se tiver uma prioridade de thread mais alta. Uma prioridade de thread é um valor numérico associado a uma thread que o escalonador de threads considera ao determinar quais threads devem ser executadas.  

### Criando uma Thread

#### 🧵 1. Estendendo a classe Thread
#### 🎯 2. Implementando a interface Runnable
#### 💡 3. Usando expressões lambda (Java 8+)
#### ⚙️ 4. Executando com ExecutorService
#### 🚀 5. Usando Callable e Future (com retorno)

### Trabalhando com daemon threads

- Uma daemon thread é uma thread que:
   - Roda em segundo plano
   - Não impede que a JVM finalize a aplicação
   - É ideal para tarefas auxiliares, como monitoramento, limpeza, verificação de eventos etc.

- 🛠️ Como criar uma Daemon Thread
    - Você pode transformar qualquer thread em daemon antes de iniciá-la com setDaemon(true)

### Gerenciando o Ciclo de Vida de uma Thread

![Estados](https://github.com/user-attachments/assets/a914a691-e031-4290-8445-fd20e6949049)

## Criando uma Thread com a API de Concorrência

* O Java inclui o pacote java.util.concurrent, que chamamos de API de Concorrência, para lidar com o complexo trabalho de gerenciamento de threads para você. 
* A API de Concorrência inclui a interface ExecutorService, que define serviços que criam e gerenciam threads. 
* Primeiro, você obtém uma instância de uma interface ExecutorService e, em seguida, envia as tarefas de serviço para serem processadas. 

### Apresentando o Executor de Thread Único

Como ExecutorService é uma interface, como obter uma instância
dele? A API de concorrência inclui a classe de fábrica Executors, que
pode ser usada para criar instâncias do objeto ExecutorService. Vamos
reescrever nosso exemplo anterior com as duas instâncias Runnable para usar um ExecutorService.

```java
try (ExecutorService service =
Executors.newSingleThreadExecutor()) {
System.out.println("begin");
service.execute(printInventory);
service.execute(printRecords);
service.execute(printInventory);
System.out.println("end");
}
```

### Enviando Tarefas

* Você pode enviar tarefas para uma instância de ExecutorService de várias maneiras.
* O método execute() recebe uma instância de Runnable e conclui a tarefa de forma assíncrona. Como o tipo de retorno do método é void, ele não nos diz nada sobre o resultado da tarefa. É considerado um método "disparar e esquecer"

#### 🔧 Resumo Principais Métodos do ExecutorService

| Método | Quando usar | O que retorna
| -- | -- | --
| execute(Runnable task) | Quando você quer executar uma tarefa sem retorno | Nada (void)
| submit(Runnable task) | Quando deseja executar uma tarefa e acompanhar seu estado | Future<?> (pode verificar conclusão)
| submit(Callable<T> task) | Quando a tarefa retorna um resultado ou pode lançar exceção | Future<T> com o resultado
| invokeAll(Collection<Callable<T>>) | Executa várias tarefas e espera todas terminarem | List<Future<T>> com os resultados
| invokeAny(Collection<Callable<T>>) | Executa várias tarefas e retorna o resultado da primeira que terminar com sucesso | T (o valor retornado por uma das tarefas)

## Escrevendo código thread-safe

### 🔐 O que é thread-safety?
- É a capacidade de um objeto funcionar corretamente mesmo quando acessado por múltiplas threads simultaneamente.

### Tecnicar para proteção de dados

#### Classes Atomicas
#### Blocos sincronizados
#### Lock framework
#### Cyclic barriers

## Usando coleções simultâneas

## Identificando problemas de encadeamento

## Trabalhando com fluxos paralelos
