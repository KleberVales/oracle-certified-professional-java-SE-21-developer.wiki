## Introdução

Projetos Java costumam ter centenas ou milhares de classes, organizadas em pacotes e depois empacotadas em arquivos .jar.

Um .jar nada mais é do que um arquivo zipado com extensão .jar, que contém código compilado, metadados e, às vezes, recursos como imagens ou arquivos de configuração.

* O problema do “JAR hell”

Aplicações modernas não usam só código que você escreveu, mas também bibliotecas externas — muitas delas de código aberto (open source), como:

Essas bibliotecas vêm em .jar e podem depender de outras bibliotecas também em .jar. Isso cria uma cadeia complexa de dependências com versões mínimas e compatibilidades — o famoso "JAR Hell": Carregamento da versão errada de uma classe, ClassNotFoundException em tempo de execução.

* Solução: Sistema de Módulos do Java (JPMS)

A partir do Java 9, foi introduzido o Java Platform Module System (JPMS) para organizar e isolar melhor os pacotes. Ele permite agrupar pacotes relacionados em módulos, que são mais controláveis que um simples .jar.

Um módulo:

Define quais pacotes ele exporta (os públicos)\
Pode declarar dependências de outros módulos\
É descrito com um arquivo especial chamado module-info.java

## Criando e executando um programa modular
## Módulos múltiplos
## Mergulhando na Declaração do Módulo
## Criando um serviço
## Descobrindo Módulos
## Comparando Tipos de Módulos
## Migrando um aplicativo