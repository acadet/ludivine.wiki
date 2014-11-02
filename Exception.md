Exceptions are derived from original JS Errors and allow you to create your custom errors.

**Example**

```typescript
class CustomException extends Exception {
    constructor(msg : string) {
        super(msg, 'CustomException');
    }
}
```

## References

### Constructors

```typescript
Exception(msg : string, name : string)
```
Builds new exception with provided message and name.

**Parameters**

*msg* Desired message

*name* Desired name

```typescript
Exception(msg : string)
```
Builds new exception with provided message. Name is set to `Exception` by default.

**Parameters**

*msg* Desired message

***

### Methods

```typescript
getMessage() : string;
```
Gets inner message.

```typescript
getName() : string;
```
Gets name of exception.

```typescript
getStackTrace() : string;
```
Gets stack trace.

```typescript
toString() : string;
```
Stringifies error.