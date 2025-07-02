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
## Escrevendo código thread-safe
## Usando coleções simultâneas
## Identificando problemas de encadeamento
## Trabalhando com fluxos paralelos
