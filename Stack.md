```typescript
Stack<T>
|> ISortableCollection<T>
    |> ICollection<T>
```

A classic stack structure (FILO).

**NB:** Browsers always move from newest to oldest elements.

## References

### Constructors

```typescript
Stack<T>()
```
Builds new stack.

```typescript
Stack<T>(source : ICollection<T>)
```
Builds new stack.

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

Ordering stack produces a new stack where newest element is the lowest.

**Example**

```typescript
stack.push(56);
stack.push(45);
stack.push(47);

orderedStack = stack.orderBy(x => x);
// orderedStack = 56 | 47 | 45
// orderedStack.top() = 45
```

```typescript
orderByDesc<U>(getter : Func<T, U>) : ISortableCollection<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

Ordering stack using descending method produces a stack where newest element is the greatest.

**Example**

```typescript
stack.push(56);
stack.push(45);
stack.push(47);

orderedStack = stack.orderByDesc(x => x);
// orderedStack = 45 | 47 | 56
// orderedStack.top() = 56
```

```typescript
pop() : T
```
Gets newest element and removes it from stack.

```typescript
push(value : T) : void
```
Adds new value to stack.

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

Array first element is newest element of stack.

**Example**

```typescript
stack.push('foo');
stack.push('bar');
stack.push('barbar');

a = stack.toArray() // barbar | bar | foo
```

```typescript
toDictionary<K, V>(keyGetter : Func<T, K>, valueGetter : Func<T, V>) : IDictionary<K, V>
```
Inherited from [ICollection](ICollection#references).

```typescript
toList() : IList<T>
```
Inherited from [ICollection](ICollection#references).

List first element is newest element of stack.

**Example**

```typescript
stack.push('foo');
stack.push('bar');
stack.push('barbar');

l = stack.toList() // barbar | bar | foo
```

```typescript
top() : T
```
Gets newest element without removing it from stack.

```typescript
union(collection : ICollection<T>) : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

Unifies using collection browser.

**Example**

```typescript
s1.push(10);
s1.push(11);
s2.push(20);
s2.push(21);

s3 = s1.union(s2); // 10 | 11 | 21 | 20
// s3.top() = 20
```

```typescript
uniq() : ICollection<T>
```
Inherited from [ICollection](ICollection#references).

Removes duplicates from oldest to newest.

**Example**

```typescript
s.push(10);
s.push(11);
s.push(11);
s.push(12);
s.push(10);

t = s.uniq(); // 10 | 11 | 12
// t.top() = 12
```