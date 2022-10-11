Allows you to set a variable of the next frame without getting the previous value.

This injector should be added when `@WrapWithCondition` can't wrap a `throw` or `return` statement because not all variables are initialized. The injector should target the same instruction as `@WrapWithCondition` and inject before `@WrapWithCondition` (i.e. be higher than the `@WrapWithCondition` injector in the mixin source code or in a mixin with a lower priority).

The handler method does _not_ receive the previous value of the variable, because it might not be initialized, but can optionally include the target method's parameters, and should return the new value for the variable.

The target variable can be specified like in `@ModifyVariable`, but the list of available variables comes from the next frame in control flow.

### Handler Methods

`private VariableType yourHandlerMethod()`

You can optionally add the enclosing method's parameters to the end, should you require them for additional context.

### Example

When wrapping the `throw` with a condition in code such as the following:
```java
int i;
if(var == null) {
	i = 22;
} else {
	if(var == var2) {
		i = 92;
	} else {
		throw new RuntimeException();
	}
}
return i;
```

you need to initialize `i` and may wish to set it to 0.
This could be done like so:
```java
@InitVariable(
	method = "targetMethod",
	at = @At("MIXINEXTRAS:THROW")
)
private int initIWhenBypassingThrow() {
	return 0;
}
```
`i` would then be set to `0` before the `throw`, so that it can be wrapped with a condition.

Note that the variable should be initialized _before_ the throw, because it'll otherwise replace the value that other Mixins assigned to it.

#### Code Diff

```diff
} else {
+	i = initIWhenBypassingThrow();
	throw new RuntimeException();
}
```