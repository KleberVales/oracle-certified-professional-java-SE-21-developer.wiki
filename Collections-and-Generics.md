# Chapter 9: Collections and Generics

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


## Sorting Data
## Introducing Sequenced Collections
## Working with Generics