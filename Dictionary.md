```
Dictionary<K, V>
|> IDictionary<K, V>
    |> ICollection<KeyValuePair<K, V>, IDictionary<K, V>>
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
Inherited from [IDictionary](IDictionary).

```typescript
find(selector : Func<KeyValuePair<K, V>, boolean>) : KeyValuePair<K, V>
```
Inherited from [ICollection](ICollection).

```typescript
forEach(action : Action<KeyValuePair<K, V>>) : void
```
Inherited from [ICollection](ICollection).

```typescript
get(key : K) : V
```
Inherited from [IDictionary](IDictionary).

```typescript
getSize() : number
```
Inherited from [IDictionary](IDictionary).

```typescript
hasKey(key : K) : boolean
```
Inherited from [IDictionary](IDictionary).

```typescript
map(action : Func<KeyValuePair<K, V>, KeyValuePair<K, V>>) : ICollection<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection).

```typescript
max(getter : Func<KeyValuePair<K, V>, number>) : KeyValuePair<K, V>
```
Inherited from [ICollection](ICollection).

```typescript
min(getter : Func<KeyValuePair<K, V>, number>) : KeyValuePair<K, V>
```
Inherited from [ICollection](ICollection).

```typescript
remove(key : K) : void
```
Inherited from [IDictionary](IDictionary).

```typescript
removeIf(func : Func<KeyValuePair<K, V>, boolean>) : void
```
Inherited from [IDictionary](IDictionary).

```typescript
select(selector : Func<KeyValuePair<K, V>, boolean>) : ICollection<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection).

```typescript
sum(getter : Func<KeyValuePair<K, V>, number>) : number
```
Inherited from [ICollection](ICollection).

```typescript
toArray() : Array<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection).

```typescript
toDictionary<A, B>(keyGetter : Func<KeyValuePair<K, V>, A>, valueGetter : Func<KeyValuePair<K, V>, B>) : IDictionary<A, B>
```
Inherited from [ICollection](ICollection).

```typescript
toList() : IList<KeyValuePair<K, V>>
```
Inherited from [ICollection](ICollection).