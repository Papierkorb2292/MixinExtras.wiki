Allows you to target `throw` statements in the target method.

This injection point searches for ATHROW opcodes in the target method and
returns a list of insns immediately prior to matching instructions. Note that
_every_ ATHROW opcode will be returned and thus every exception throw will be implicitly specified. To
specify a particular ATHROW use the `ordinal` parameter. The injection
point accepts the following parameters from `@At`:

__ordinal__:

  The ordinal position of the ATHROW opcode to match, if not specified
  then the injection point returns _all_ ATHROW opcodes. For example
  if the ATHROW opcode appears 3 times in the method and you want to match
  the 3rd then you can specify an _ordinal_ of `2` (ordinals are
  zero-indexed). The default value is `-1` which supresses ordinal
  matching

### Example:

```java
@Inject(
	method = "targetMethod",
	at = @At(value = "MIXINEXTRAS:THROW")
)
private void warnAboutException(CallbackInfo ci) {
    System.out.println("An exception is about to be thrown!");
}
```

Note that if `value` is the only parameter specified, it can be
omitted:
`@At("MIXINEXTRAS:THROW")`