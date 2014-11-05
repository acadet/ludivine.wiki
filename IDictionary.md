```
IDictionary<K, V>
|> ICollection<KeyValuePair<K, V>>
```

Dictionary interface. `K` types keys and `V` values.

### Current implementations

* [Dictionary](Dictionary)

## References

### Methods

```typescript
add(key : K, value : V) : void
```
Adds new key/value pair. Throws error if key is already existing.

**Parameters**

*key* Key

*value* Paired value

```typescript
get(key : K) : V
```
Gets value from provided key. Throws error if key does not exist.

*key* Key

```typescript
getSize() : number
```
Returns size of dictionary.

```typescript
hasKey(key : K) : boolean
```
Tests if key exists.

**Parameters**

*key* Key

```typescript
remove(key : K) : void
```
Removes pair from dictionary. Throws error if key does not exist.

**Parameters**

*key* Key

```typescript
removeIf(func : Func<KeyValuePair<K, V>, boolean>) : void
```
Removes each pair matching provided condition.

**Parameters**

*func* Returns true if element has to be removed