```
SortedList<A, B>
|> IListableCollection<A>
    |> ISortableCollection<A>
        |> ICollection<A>
```

Sorted list. Each operation keeps the list sorted. `SortedList` is double typed: `A` types elements, `B` types comparable value.

**Example**

```typescript
class Person {
    name : string;
    age : number;
}

p1 = new Person();
p1.age = 34;
p2 = new Person();
p2.age = 17;

list = new SortedList<Person, number>(x => x.age);
list.add(p1);
list.add(p2);
// list = p2 | p1
```

## References

### Constructors

```typescript
SortedList<A, B>(getter : Func<A, B>)
```
Creates new ascending sorted list.

**Parameters**

*getter* Returns comparable value from any element of list

```typescript
SortedList<A, B>(getter : Func<A, B>, ascending : boolean)
```
Creates new sorted list with specified order.

**Parameters**

*getter* Returns comparable value from any element of list

*ascending* True if list has to be ascending, false otherwise

***

### Methods

```typescript
add(value : A) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
average(getter : Func<A, number>) : number
```
Inherited from [ICollection](ICollection#references).

```typescript
exists(selector : Func<A, boolean>) : boolean
```
Inherited from [ICollection](ICollection#references).

```typescript
find(selector : Func<A, boolean>) : A
```
Inherited from [ICollection](ICollection#references).

```typescript
forEach(action : Action<A>) : void
```
Inherited from [ICollection](ICollection#references).

```typescript
getAt(index : number) : A
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
getLength() : number
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
intersect(collection : ICollection<A>) : ICollection<A>
```
Inherited from [ICollection](ICollection#references).

```typescript
map(action : Func<A, A>) : ICollection<A>
```
Inherited from [ICollection](ICollection#references).

```typescript
max(getter : Func<A, number>) : A
```
Inherited from [ICollection](ICollection#references).

```typescript
min(getter : Func<A, number>) : A
```
Inherited from [ICollection](ICollection#references).

```typescript
orderBy<C>(getter : Func<A, C>) : ISortableCollection<A>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
orderByDesc<C>(getter : Func<A, C>) : ISortableCollection<A>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
remove(value : A) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
removeAt(index : number) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
removeIf(func : Func<A, boolean>) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
reverse() : ISortableCollection<A>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
select(selector : Func<A, boolean>) : ICollection<A>
```
Inherited from [ICollection](ICollection#references).

```typescript
sum(getter : Func<A, number>) : number
```
Inherited from [ICollection](ICollection#references).

```typescript
toArray() : Array<A>
```
Inherited from [ICollection](ICollection#references).

```typescript
toDictionary<K, V>(keyGetter : Func<A, K>, valueGetter : Func<A, V>) : IDictionary<A, V>
```
Inherited from [ICollection](ICollection#references).

```typescript
toList() : IList<A>
```
Inherited from [ICollection](ICollection#references).

```typescript
union(collection : ICollection<A>) : ICollection<A>
```

```typescript
uniq() : ICollection<A>
```