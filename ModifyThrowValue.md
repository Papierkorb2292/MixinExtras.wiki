NB: Not to be confused with [ModifyExpressionValue](https://github.com/LlamaLad7/MixinExtras/wiki/ModifyExpressionValue) or [ModifyReturnValue](https://github.com/LlamaLad7/MixinExtras/wiki/ModifyReturnValue)

Allows you to tweak the value being thrown in a method.

Your handler method receives the `Throwable` about to be thrown (optionally followed by the enclosing method's parameters), and should return the adjusted value.

Should be used in favour of `RedirectExit`s with the `throw modify(throwable)` pattern, as that pattern does not chain when multiple people do it, whereas this does.

### Example

When targeting code such as the following:
```java
throw new IllegalArgumentException("Paramater can't be null");
```
you may wish to add a suppressed exception to the exception.

This could be done like so:
```java
@ModifyThrowValue(
	method = "targetMethod",
	at = @At("MIXINEXTRAS:THROW")
)
private Throwable addSuppressedException(Throwable original) {
	original.addSuppressed(getSuppressed());
	return original;
}
```

Multiple mods can do this at the same time, and all their modifications will be applied.

#### Code diff

```diff
- throw new IllegalArgumentException("Paramater can't be null");
+ throw addSuppressedException(new IllegalArgumentException("Paramater can't be null"));
```