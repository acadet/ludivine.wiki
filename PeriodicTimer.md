Generic periodic timer. Executes specific action each period.

## References

### Constructors

```typescript
PeriodicTimer<T>(handler : Action<T>, period : number)
```
Builds and starts timer.

**Parameters**

*handler* Action to execute

*period* Period in milliseconds

```typescript
PeriodicTimer<T>(handler : Action<T>, period : number, argument : T)
```
Builds and starts timer.

**Parameters**

*handler* Action to execute

*period* Period in milliseconds

*argument* Argument for handler

***

### Methods

```typescript
stop() : void
```
Stops timer.