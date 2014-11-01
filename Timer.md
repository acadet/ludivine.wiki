Generic timer.

## References

### Constructors

```typescript
Timer<T>(handler : Action<T>, delay : number)
```
Builds and starts timer.

**Parameters**

*handler* Action to run

*delay* Delay in milliseconds

```typescript
Timer<T>(handler : Action<T>, delay : number, argument : T)
```
Builds and starts timer.

**Parameters**

*handler* Action to run

*delay* Delay in milliseconds

*argument* Argument for handler

### Methods

```typescript
stop() : void
```
Stops timer.