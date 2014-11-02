```
LinkedList<T>
|> IList<T>
    |> IListableCollection<T>
        |> ISortableCollection<T, IListableCollection<T>>
            |> ICollection<T, IListableCollection<T>>
|> ISortableCollection<T, LinkedList<T>>
    |> ICollection<T, LinkedList<T>>
```

Implementation of [IList](IList) using linked elements.

## References

### Constructors

```typescript
LinkedList<T>()
```
Builds new list.

***

### Methods

```typescript
add(value : T) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
find(selector : Func<T, boolean>) : T
```
Inherited from [ICollection](ICollection#references).

```typescript
forEach(action : Action<T>) : void
```
Inherited from [ICollection](ICollection#references).

```typescript
getAt(index : number) : T
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
getLength() : number
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
insertAt(index : number, value : T) : void
```
Inherited from [IList](IList#references).

```typescript
map(action : Func<T, T>) : LinkedList<T>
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
orderBy<U>(getter : Func<T, U>) : LinkedList<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
orderByDesc<U>(getter : Func<T, U>) : LinkedList<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
remove(value : T) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
removeAt(index : number) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
removeIf(func : Func<T, boolean>) : void
```
Inherited from [IListableCollection](IListableCollection#references).

```typescript
reverse() : LinkedList<T>
```
Inherited from [ISortableCollection](ISortableCollection#references).

```typescript
select(selector : Func<T, boolean>) : LinkedList<T>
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