```
ArrayList<T>
|> IList<T>
    |> IListableCollection<T>
        |> ISortableCollection<T, IListableCollection<T>>
            |> ICollection<T, IListableCollection<T>>
```

Implementation of [IList](IList) using array.

## References

### Constructors

```typescript
ArrayList<T>()
```
Builds new list.

***

### Methods

```typescript
add(value : T) : void
```
Inherited from [IListableCollection](../IListableCollection#references).

```typescript
getAt(index : number) : T
```
Inherited from [IListableCollection](../IListableCollection#references).

```typescript
getLength() : number
```
Inherited from [IListableCollection](../IListableCollection#references).

```typescript
insertAt(index : number, value : T) : void
```
Inherited from [IList](../IList#references).

```typescript
orderBy<U>(getter : Func<T, U>) : ArrayList<T>
```
Inherited from [ISortableCollection](../ISortableCollection#references).

```typescript
orderByDesc<U>(getter : Func<T, U>) : ArrayList<T>
```
Inherited from [ISortableCollection](../ISortableCollection#references).

```typescript
remove(value : T) : void
```
Inherited from [IListableCollection](../IListableCollection#references).

```typescript
removeAt(index : number) : void
```
Inherited from [IListableCollection](../IListableCollection#references).

```typescript
removeIf(func : Func<T, boolean>) : void
```
Inherited from [IListableCollection](../IListableCollection#references).

```typescript
reverse() : ArrayList<T>
```
Inherited from [ISortableCollection](../ISortableCollection#references).