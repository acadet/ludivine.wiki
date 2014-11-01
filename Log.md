A classic log implementation. Developers can set desired level of log with `LogLevel` enum:

* **Debug**: All messages (default)
* **Test**: All messages except debug ones
* **Production**: Only warnings and errors
* **Opaque**: Only errors

## References

### Methods

```typescript
static debug(msg : string) : void
```
Prints a debug message.

**Parameters**

*msg* Message to print

```typescript
static error(error : Exception) : void
```
Prints an error.

**Parameters**

*error* [Error](https://github.com/acadet/ludivine/wiki/Exception) to use

```typescript
static inform(msg : string) : void
```
Prints information.

**Parameters**

*msg* Desired information

```typescript
static setLevel(level : LogLevel) : void
```
Sets current level of log.

**Parameters**

*level* Log level (see above)

```typescript
static warn(msg : string) : void
```
Prints warning.

**Parameters**

*msg* Desired message