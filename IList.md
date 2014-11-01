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