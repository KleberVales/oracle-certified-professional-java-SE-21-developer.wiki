# Chapter 9: Coleções e Genéricos

## Collection APIs

### 🌱 Hierarquia simplificada:

```text
Iterable<E>  ←  Collection<E>  ←  List<E> / Set<E> / Queue<E> etc.
```
#### Iterable

Método | Descrição
--     |    --
Iterator<E> iterator() | Retorna um Iterator para percorrer a coleção.
void forEach(Consumer<? super E> action) | Executa uma ação para cada elemento da coleção.
Spliterator<E> spliterator() | Retorna um Spliterator (usado para paralelismo e streams).

#### Collection

Método | Descrição
--     |   --
int size() | Retorna o número de elementos da coleção.
boolean isEmpty() | Verifica se a coleção está vazia.
boolean contains(Object o) | Verifica se um elemento está presente.
boolean add(E e) | Adiciona um elemento à coleção.
boolean remove(Object o) | Remove um único elemento da coleção.
void clear() | Remove todos os elementos.
Object[] toArray() | Retorna um array com todos os elementos.
<T> T[] toArray(T[] a) | Retorna um array tipado com os elementos.
boolean containsAll(Collection<?> c) | Verifica se todos os elementos de uma coleção estão presentes.
boolean addAll(Collection<? extends E> c) | Adiciona todos os elementos da coleção passada.
boolean removeAll(Collection<?> c) | Remove todos os elementos da coleção passada.
boolean retainAll(Collection<?> c) | Mantém apenas os elementos que também estão na coleção passada.
boolean equals(Object o) | Compara duas coleções.
int hashCode() | Retorna o código hash da coleção.
boolean removeIf(Predicate<? super E> filter) | Remove os elementos que satisfazem o predicado.
Stream<E> stream() | Retorna um Stream sequencial.
Stream<E> parallelStream() | Retorna um Stream paralelo.

#### List

Método | Descrição
--     |   --
void add(int index, E element) | Insere um elemento em uma posição específica.
E get(int index) | Retorna o elemento da posição indicada.
E set(int index, E element) | Substitui o elemento da posição indicada.
E remove(int index) | Remove o elemento da posição indicada.
int indexOf(Object o) | Retorna o índice da primeira ocorrência do objeto.
int lastIndexOf(Object o) | Retorna o índice da última ocorrência do objeto.
List<E> subList(int fromIndex, int toIndex) | Retorna uma parte da lista entre os índices.
ListIterator<E> listIterator() | Retorna um ListIterator bidirecional da lista.
ListIterator<E> listIterator(int index) | Retorna um ListIterator começando em uma posição específica.

#### Queue

Método | Tipo de retorno | Lança exceção? | Descrição
-- | -- | -- | --
add(E e) | boolean | ✅ sim | Insere um elemento na fila; lança exceção se não for possível.
offer(E e) | boolean | ❌ não | Tenta inserir um elemento; retorna false se não conseguir.
remove() | E | ✅ sim | Remove e retorna o primeiro elemento da fila.
poll() | E | ❌ não | Remove e retorna o primeiro elemento, ou null se a fila estiver vazia.
element() | E | ✅ sim | Retorna o primeiro elemento sem removê-lo.
peek() | E | ❌ não | Retorna o primeiro elemento sem remover, ou null se a fila estiver vazia.

#### Deque
Vamos ver agora os métodos adicionados pela interface Deque, que é uma extensão da interface Queue e representa uma fila dupla, ou seja, uma estrutura onde você pode inserir e remover elementos tanto do início quanto do fim.

#### Map
Vamos agora ver os métodos adicionados pela interface Map<K, V>, que é diferente das interfaces Collection, List, Set, Queue e Deque, pois ela não herda de Collection, já que ela trabalha com pares chave-valor (key-value) em vez de elementos individuais.


## Ordenação de dados
Java oferece duas formas principais de ordenar objetos:

Interface | Para quê serve? | Quem define a ordem?
-- | -- | --
Comparable<T> | Ordem natural | O próprio objeto define como se compara com outro
Comparator<T> | Ordem personalizada | Um objeto externo define como dois objetos são comparados

### 🌳 TreeSet e TreeMap
Essas estruturas mantêm os elementos ordenados automaticamente:

* TreeSet: armazena elementos únicos em ordem
* TreeMap: armazena pares chave-valor com as chaves ordenadas

Ambas usam:

* A ordem natural (Comparable)
* Ou uma ordem personalizada (Comparator passado no construtor)

## Sequenced Collections
A partir do Java 21, foram introduzidas três novas interfaces na API de Collections:

* SequencedCollection
* SequencedSet
* SequencedMap

Essas interfaces fazem parte da iniciativa de melhorar o controle da ordem dos elementos dentro das coleções.

### 📌 O que são Sequenced Collections?
Uma coleção sequenciada é aquela onde a ordem de encontro (encounter order) dos elementos está bem definida e pode ser reproduzida de forma consistente.

Isso quer dizer:

✅ É possível iterar sobre os elementos sempre na mesma ordem.
🚫 Não significa que os elementos precisam estar ordenados (como em TreeSet), apenas que a ordem de inserção ou processamento é preservada.

🧱 Interfaces
Interface | Descrição
-- | --
SequencedCollection | Interface base para listas com ordem definida. Estende Collection.
SequencedSet | Estende Set e SequencedCollection. Garante unicidade e ordem.
SequencedMap | Estende Map. Permite iteração ordenada das entradas (chave → valor).

## Working with Generics
Generics permitem que você escreva código reutilizável e seguro em tempo de compilação, usando tipos como parâmetros. Isso evita ClassCastException e elimina a necessidade de castings manuais.

### 🧱 Criando uma classe genérica

```java
public class Caixa<T> {
    private T valor;

    public void setValor(T valor) {
        this.valor = valor;
    }

    public T getValor() {
        return valor;
    }
}
```