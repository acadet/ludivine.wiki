```typescript
Queue<T>
|> ISortableCollection<T, Queue<T>>
    |> ICollection<T, Queue<T>>
```

A classic queue structure (FIFO).

## References

### Constructors

```typescript
Queue<T>()
```
Builds new queue.

***

### Methods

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
map(action : Func<T, T>) : Queue<T>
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
orderBy<U>(getter : Func<T, U>) : Queue<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

Ordering queue produces a new queue where oldest element is the lowerest.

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
orderByDesc<U>(getter : Func<T, U>) : Queue<T>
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
reverse() : Queue<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
select(selector : Func<T, boolean>) : Queue<T>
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

```typescript
top() : T
```
Gets oldest element without removing it from queue.