```
ISortableCollection<T, S extends ISortableCollection<any, any>>
|> ICollection<T, S>
```

Interface for any sortable collection (where there is an order relation). `T` types elements and `S` implementing structure. 

Some methods returns new instance of calling structure. For instance, calling `reverse()` on `Stack` will return a new `Stack`.

### Current implementations

* [ArrayList](ArrayList)
* [LinkedList](LinkedList)
* [Queue](Queue)
* [SortedList](SortedList)
* [Stack](Stack)

## References

### Methods

```typescript
orderBy<U>(getter : Func<T, U>) : S
```
Orders collection using ascending method.

**Parameters**

*getter* Returns comparable value

```typescript
orderByDesc<U>(getter : Func<T, U>) : S
```
Orders collection using descending method.

**Parameters**

*getter* Returns comparable value

```typescript
reverse() : S
```
Reverses whole collection order.