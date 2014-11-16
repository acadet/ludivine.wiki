Base interface for collections which provides generic operations. `T` types content.

Some operations return new instance of original caller. For instance, calling `select()` on a [Queue](Queue) will return a new [Queue](Queue).

### Current implementations

* [ArrayList](ArrayList)
* [Dictionary](Dictionary)
* [LinkedList](LinkedList)
* [Queue](Queue)
* [SortedList](SortedList)
* [Stack](Stack)

## References

### Methods

```typescript
average(getter : Func<T, number>) : number
```
Computes average value from element using provided getter.

**Parameters**

*getter* Returns value to compute for any element

```typescript
exists(selector : Func<T, boolean>) : boolean
```
Tests if there is an element matching provided condition.

**Parameters**

*selector* Condition to match

```typescript
find(selector : Func<T, boolean>) : T
```
Finds first element matching condition. Default result is `null`.

**Parameters**

*selector* Condition to match

```typescript
forEach(action : Action<T>) : void
```
Applies provided action to each element of collection. Mind order of collection is preserved.

**Parameters**

*action* Application

```typescript
intersect(collection : ICollection<T>) : ICollection<T>
```
Computes intersection of two collections.

**Parameters**

*collection* Data source

```typescript
map(action : Func<T, T>) : ICollection<T>
```
Applies operation to each element and returns edited collection.

**Parameters**

*action* Map operation

```typescript
max(getter : Func<T, number>) : T
```
Computes maximum from elements using provided getter.

**Parameters**

*getter* Returns value to use for any element

```typescript
min(getter : Func<T, number>) : T
```
Computes minimum from elements using provided getter.

**Parameters**

*getter* Returns value to use for any element

```typescript
select(selector : Func<T, boolean>) : ICollection<T>
```
Applies a filter on collection.

**Parameters**

*selector* Returns true if element must be kept

```typescript
sum(getter : Func<T, number>) : number
```
Sums values from elements using provided getter.

**Parameters**

*getter* Returns value to sum for any element

```typescript
toArray() : Array<T>
```
Reproduces collection as an array.

```typescript
toDictionary<K, V>(keyGetter : Func<T, K>, valueGetter : Func<T, V>) : IDictionary<K, V>
```
Reproduces collection as a dictionary.

**Parameters**

*keyGetter* Returns key from source element

*valueGetter* Returns value from source element

```typescript
toList() : IList<T>
```
Reproduces collection as a list.

```typescript
union(collection : ICollection<T>) : ICollection<T>
```
Gathers two collections. Duplicates are removed.

**Parameters**

*collection* Data source

```typescript
uniq() : ICollection<T>
```
Removes duplicates from collection.