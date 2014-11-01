Exceptions are derived from original JS Errors and allow you to create your custom errors.

## References

```typescript
Exception(msg : string, name : string)
```
Builds new exception with provided message and name.

---

```typescript
Exception(msg : string)
```
Builds new exception with provided message. Name is set to `Exception` by default.

***

```typescript
getMessage() : string;
```
Gets inner message.

---

```typescript
getName() : string;
```
Gets name of exception.

---

```typescript
getStackTrace() : string;
```
Gets stack trace.

---

```typescript
toString() : string;
```
Stringifies error.