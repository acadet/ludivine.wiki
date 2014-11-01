Pairs generic key and value. Used by [Dictionaries](https://github.com/acadet/ludivine/wiki/Dictionary).

## References

### Constructors

```typescript
KeyValuePair<T, U>()
```
Builds a new pair.

```typescript
KeyValuePair<T, U>(key : T)
```
Builds a new pair.

**Parameters**

*key* Key to set

```typescript
KeyValuePair<T, U>(key : T, value : U)
```
Builds a new pair.

**Parameters**

*key* Key to set

*value* Value to set

***

### Methods

```typescript
getKey() : T
```
Returns key.

```typescript
getValue() : U
```
Gets value.

```typescript
setKey(key : T) : void
```
Sets key.

**Parameters**

*key* Desired key

```typescript
setValue(value : U) : void
```
Sets value.

**Parameters**

*value* Desired value