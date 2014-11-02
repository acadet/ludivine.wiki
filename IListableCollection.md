```
IListableCollection<T>
|> ISortableCollection<T, IListableCollection<T>>
    |> ICollection<T, IListableCollection<T>>
```

Interface for listable collections, whatever complexity they have ([ArrayList](ArrayList), [SortedList](SortedList) etc.). `T` types elements.

### Current implementations

* [ArrayList](ArrayList)
* [LinkedList](LinkedList)
* [SortedList](SortedList)

## References

### Methods

```typescript
add(value : T) : void
```
Adds new item to list.

**Parameters**

*value* Value

```typescript
getAt(index : number) : T
```
Gets element at specified index. Throws error if index is unbound.

**Parameters**

*index* Index

```typescript
getLength() : number
```
Gets length of list.

```typescript
remove(value : T) : void
```
Removes element from list. If element is in multiple times, removes only once.

**Parameters**

*value* Value

```typescript
removeAt(index : number) : void
```
Removes element at specified index. Throws error if index is unbound.

**Parameters**

*index* Index

```typescript
removeIf(func : Func<T, boolean>) : void
```
Removes all elements matching provided condition.

**Parameters**

*func* Returns true if element has to be removed