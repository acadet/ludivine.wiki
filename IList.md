```
IList<T>
|> IListableCollection<T>
    |> ISortableCollection<T>
        |> ICollection<T>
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
**add** | O(1) / O(1) | O(1) / O(1)
**average** | O(n) / O(1) | O(n) / O(1)
**exists** | At worst O(n) / O(1) | At worst O(n) / O(1)
**find** | At worst O(n) / O(1) | At worst O(n) / O(1)
**forEach** | O(n) / O(1) | O(n) / O(1)
**getAt** | :star: O(1) / O(1) | At worst O(n) / O(1)
**getLength** | O(1) / O(1) | O(1) / O(1)
**insertAt** | O(n) / O(1) | :star: At worst O(n) / O(1)
**intersect** | O(n) / O(n) | O(n) / O(n)
**map** | O(n) / O(n) | O(n) / O(n)
**max** | O(n) / O(1) | O(n) / O(1)
**min** | O(n) / O(1) | O(n) / O(1)
**orderBy** | O(nlog (n)) / O(n) | O(nlog (n)) / O(n)
**orderByDesc** | O(nlog (n)) / O(n) | O(nlog (n)) / O(n)
**remove** | O(n) / O(n) | :star: At worst O(n) / O(1)
**removeAt** | O(n) / O(n) | :star: At worst O(n) / O(1)
**removeIf** | O(n) / O(n) | :star: O(n) / O(1)
**reverse** | :star: O(n) / O(n) | O(n) / O(n)
**select** | O(n) / At worst O(n) | O(n) / At worst O(n)
**sum** | O(n) / O(1) | O(n) / O(1)
**toArray** | O(n) / O(n) | O(n) / O(n)
**toDictionary** | O(n) / O(n) | O(n) / O(n)
**toList** | O(n) / O(n) | O(n) / O(n)
**union** | O(n) / O(n) | O(n) / O(n)
**uniq** | O(n) / O(n) | O(n) / O(n)

**NB:** [LinkedList](LinkedList) guzzlers more space than a classic [ArrayList](ArrayList).