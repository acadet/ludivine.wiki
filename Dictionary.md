```
Dictionary<K, V>
|> IDictionary<K, V>
    |> ICollection<KeyValuePair<K, V>>
```

Implementation of [IDictionary](IDictionary).

## References

### Constructors

```typescript
Dictionary<K, V>()
```
Builds new dictionary.

```typescript
Dictionary<K, V>(source : ICollection<KeyValuePair<K, V>>)
```
Builds new dictionary.

**Parameters**

*source* Data source

***

### Methods

```typescript
add(key : K, value : V) : void
```
Inherited from [IDictionary](IDictionary#references).

```typescript
average(getter : Func<KeyValuePair<K, V>, number>) : number
```
Inherited from [ICollection](ICollection#references).

```typescript
exists(selector : Func<KeyValuePair<K, V>, boolean>) : boolean
```
Inherited from [ICollection](ICollection#references).

```typescript
find(selector : Func<KeyValuePair<K, V>, boolean>) : KeyValuePair<K, V>
```
Inherited from [ICollection](ICollection#references).

```typescript
forEach(action : Action<KeyValuePair<K, V>>) : void
```
Inherited from [ICollection](ICollection#references).

```typescript
get(key : K) : V
```
Inherited from [IDictionary](IDictionary#references).

```typescript
getSize() : number
```
Inherited from [IDictionary](IDictionary#references).

```typescript
hasKey(key : K) : boolean
```
Inherited from [IDictionary](IDictionary#references).

```typescript
intersect(collection : ICollection<KeyValuePair<K, V>>) : ICollection<KeyValuePair<K, V>>
```
Computes intersection of two collections.

```typescript
map(action : Func<KeyValuePair<K, V>, KeyValuePair<K, V>>) : ICollection<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection#references).

```typescript
max(getter : Func<KeyValuePair<K, V>, number>) : KeyValuePair<K, V>
```
Inherited from [ICollection](ICollection#references).

```typescript
min(getter : Func<KeyValuePair<K, V>, number>) : KeyValuePair<K, V>
```
Inherited from [ICollection](ICollection#references).

```typescript
remove(key : K) : void
```
Inherited from [IDictionary](IDictionary#references).

```typescript
removeIf(func : Func<KeyValuePair<K, V>, boolean>) : void
```
Inherited from [IDictionary](IDictionary#references).

```typescript
select(selector : Func<KeyValuePair<K, V>, boolean>) : ICollection<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection#references).

```typescript
sum(getter : Func<KeyValuePair<K, V>, number>) : number
```
Inherited from [ICollection](ICollection#references).

```typescript
toArray() : Array<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection#references).

```typescript
toDictionary<A, B>(keyGetter : Func<KeyValuePair<K, V>, A>, valueGetter : Func<KeyValuePair<K, V>, B>) : IDictionary<A, B>
```
Inherited from [ICollection](ICollection#references).

```typescript
toList() : IList<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection#references).

```typescript
union(collection : ICollection<KeyValuePair<K, V>>) : ICollection<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection#references).

```typescript
uniq() : ICollection<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection#references).