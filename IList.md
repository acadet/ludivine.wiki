```
IList<T>
|> IListableCollection<T>
    |> ISortableCollection<T, IListableCollection<T>>
        |> ICollection<T, IListableCollection<T>>
```

Interface for simple lists. `T` types elements.

### Current implementations

* [ArrayList](ArrayList)
* [LinkedList](LinkedList)

## References

```typescript
insertAt(index : number, value : T) : void
```
Inserts value at specified index.

**Parameters**

*index* Index

*value* Value

## Implementation performances

Choosing a list implementation may alter your performances. Here is a sum up of what implementation you should choose to fit your needs (time/space complexity).

 | [ArrayList](ArrayList) | [LinkedList](LinkedList)
--- | --- | ---
**add** | O(1)/O(1) | O(1)/O(1)
**getAt** | :star: O(1)/O(1) | At worst O(n)/O(1)
**getLength** | O(1)/O(1) | O(1)/O(1)
**insertAt** | O(n)/O(1) | :star: At worst O(n)/O(1)
**orderBy** | O(nlog (n))/O(n) | O(nlog (n))/O(n)
**remove** | O(n)/O(n) | :star: At worst O(n)/O(1)
**removeAt** | O(n)/O(n) | :star: At worst O(n)/O(1)
**removeIf** | O(n)/O(n) | :star: O(n)/O(1)