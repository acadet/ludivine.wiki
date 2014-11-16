```typescript
Queue<T>
|> ISortableCollection<T>
    |> ICollection<T>
```

A classic queue structure (FIFO).

**NB:** Browsers always move from oldest to newest element.

## References

### Constructors

```typescript
Queue<T>()
```
Builds new queue.

```typescript
Queue<T>(source : ICollection<T>)
```
Builds new queue.

**Parameters**

*source* Data source

***

### Methods

```typescript
average(getter : Func<T, number>) : number
```
Inherited from [ICollection](ICollection#references).

```typescript
exists(selector : Func<T, boolean>) : boolean
```
Inherited from [ICollection](ICollection#references).

```typescript
find(selector : Func<T, boolean>) : T
```
Inherited from [ICollection](ICollection#references).

```typescript
forEach(action : Action<T>) : void
```
Inherited from [ICollection](ICollection#references).

**Example**

```typescript
queue.push('foo');
queue.push('bar');
queue.push('foobar');

queue.forEach(x => console.log(x)); // foo | bar | foobar
```

```typescript
getSize() : number
```
Returns current size.

```typescript
intersect(collection : ICollection<T>) : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

```typescript
map(action : Func<T, T>) : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

```typescript
max(getter : Func<T, number>) : T
```
Inherited from [ICollection](ICollection#references).

```typescript
min(getter : Func<T, number>) : T
```
Inherited from [ICollection](ICollection#references).

```typescript
orderBy<U>(getter : Func<T, U>) : ISortableCollection<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

Ordering queue produces a new queue where oldest element is the lowest.

**Example**

```typescript
queue.push(56);
queue.push(45);
queue.push(47);

orderedQueue = queue.orderBy(x => x);
// orderedQueue = 45 | 47 | 56
// orderedQueue.top() = 45
```

```typescript
orderByDesc<U>(getter : Func<T, U>) : ISortableCollection<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

Ordering queue using descending method produces a queue where oldest element is the greatest.

**Example**

```typescript
queue.push(56);
queue.push(45);
queue.push(47);

orderedQueue = queue.orderByDesc(x => x);
// orderedQueue = 56 | 47 | 45
// orderedQueue.top() = 56
```

```typescript
pop() : T
```
Gets oldest element and removes it from queue.

```typescript
push(value : T) : void
```
Adds element in queue.

**Parameters**

*value* Value

```typescript
reverse() : ISortableCollection<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
select(selector : Func<T, boolean>) : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

```typescript
sum(getter : Func<T, number>) : number
```
Inherited from [ICollection](ICollection#references).

```typescript
toArray() : Array<T>
```
Inherited from [ICollection](ICollection#references).

Array first element is oldest element of queue.

**Example**

```typescript
queue.push('foo');
queue.push('bar');
queue.push('foobar');

a = queue.toArray(); // foo | bar | foobar
```

```typescript
toDictionary<K, V>(keyGetter : Func<T, K>, valueGetter : Func<T, V>) : IDictionary<K, V>
```
Inherited from [ICollection](ICollection#references).

```typescript
toList() : IList<T>
```
Inherited from [ICollection](ICollection#references).

List first element is oldest element of queue.

**Example**

```typescript
queue.push('foo');
queue.push('bar');
queue.push('foobar');

l = queue.toList(); // foo | bar | foobar
```

```typescript
top() : T
```
Gets oldest element without removing it from queue.

```typescript
union(collection : ICollection<T>) : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

Extra elements from data source are appended to queue.

**Example**

```typescript
q1.push(10);
q1.push(11);
q2.push(20);
q2.push(21);

q3 = q1.union(q2); // 10 | 11 | 20 | 21
// q3.top() = 10
```

```typescript
uniq() : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

Removes from oldest to newest.

**Example**

```typescript
q.push(10);
q.push(20);
q.push(20);
q.push(30);
q.push(10);

p = q.uniq(); // 10 | 20 | 30
// p.top() = 10
```