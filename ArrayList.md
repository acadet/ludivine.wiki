```
ArrayList<T>
|> IList<T>
    |> IListableCollection<T>
        |> ISortableCollection<T, IListableCollection<T>>
            |> ICollection<T, IListableCollection<T>>
```

Implementation of [IList](IList) using array.

## References

```typescript
add(value : T) : void
```
Inherited from [IListableCollection](IListableCollection#references).