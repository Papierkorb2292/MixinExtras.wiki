Allows you to replace a `throw` or `return` statement with a call to your handler.

Your handler receives the argument of the statement, if it has one, (optionally followed by the enclosing method's parameters) and should return void.

### Handler Methods

| Targeted operation | Handler signature |
| --------------- | --------------- |
| Throw statement | `private void yourHandlerMethod(Throwable throwable)` |
| Void return statement | `private void yourHandlerMethod()` |
| Non-void return statement | `private void yourHandlerMethod(ReturnType returnValue)` |

In all of these cases, you can optionally add the enclosing method's parameters to the end, should you require them for additional context.

### Example

When targeting code such as the following:
```java
throw new IllegalArgumentException("Parameter can't be null");
```
you may wish to remove the `throw` statement.

This could be done like so:
```java
@RedirectExit(
	method = "targetMethod",
	at = @At("MIXINEXTRAS:THROW")
)
private void allowNullParameter(Throwable throwable) { }
```

#### Code Diff

```diff
- throw new IllegalArgumentException("Paramater can't be null")
+ allowNullParameter(new IllegalArgumentException("Paramater can't be null"))
```