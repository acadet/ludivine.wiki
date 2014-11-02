```typescript
Stack<T>
|> ISortableCollection<T, Stack<T>>
    |> ICollection<T, Stack<T>>
```

A classic stack structure (FILO).

## References

### Constructors

```typescript
Stack<T>()
```
Builds new stack.

***

### Methods

```typescript
find(selector : Func<T, boolean>) : T
```
Inherited from [ICollection](ICollection).

```typescript
forEach(action : Action<T>) : void
```
Inherited from [ICollection](ICollection).

```typescript
getSize() : number
```
Returns current size.

```typescript
map(action : Func<T, T>) : Stack<T>
```
Inherited from [ICollection](ICollection).

```typescript
max(getter : Func<T, number>) : T
```
Inherited from [ICollection](ICollection).

```typescript
min(getter : Func<T, number>) : T
```
Inherited from [ICollection](ICollection).

```typescript
orderBy<U>(getter : Func<T, U>) : Stack<T>
```
Inherited from [ISortableCollection](ISortableCollection).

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
orderByDesc<U>(getter : Func<T, U>) : Stack<T>
```
Inherited from [ISortableCollection](ISortableCollection).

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
reverse() : Stack<T>
```
Inherited from [ISortableCollection](ISortableCollection).

```typescript
select(selector : Func<T, boolean>) : Stack<T>
```
Inherited from [ICollection](ICollection).

```typescript
sum(getter : Func<T, number>) : number
```
Inherited from [ICollection](ICollection).

```typescript
toArray() : Array<T>
```
Inherited from [ICollection](ICollection).

```typescript
top() : T
```
Gets newest element without removing it from stack.