
`class ForgeRule : Forge, MethodRule`

A JUnit rule to keep your test class clean and automate the creation of fake data.

It provides a [Forge](Forge) with the seed reset on each test, and will inject forgery on fields/properties
annotated with [Forgery](Forgery).

In case of failure, the seed of the [Forge](Forge) is printed to the [System.err](https://docs.oracle.com/javase/6/docs/api/java/lang/System.html#err) output stream, allowing
you to reproduce consistently failing tests.

### Parameters

`ruleSeed` - the seed to reset the [Forge](Forge) for each test

## Constructors

### &lt;init&gt;

`ForgeRule(ruleSeed: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = 0L)`

A JUnit rule to keep your test class clean and automate the creation of fake data.

It provides a [Forge](Forge) with the seed reset on each test, and will inject forgery on fields/properties
annotated with [Forgery](Forgery).

In case of failure, the seed of the [Forge](Forge) is printed to the [System.err](https://docs.oracle.com/javase/6/docs/api/java/lang/System.html#err) output stream, allowing
you to reproduce consistently failing tests.

##### Parameters

`ruleSeed` - the seed to reset the [Forge](Forge) for each test
## Functions

### apply

`fun apply(base: Statement, method: FrameworkMethod, target: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`): Statement`

**Inheritdoc**


### withFactory

`fun <reified T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> withFactory(forgeryFactory: ForgeryFactory<T>): `[`ForgeRule`](ForgeRule)

Adds a factory to the forge. This is the best way to extend a forge and provides means to
create custom forgeries.

##### Parameters

`T` - the type the [ForgeryFactory](ForgeryFactory) will be able to forge

`forgeryFactory` - the factory to be used

**Return**
the same [ForgeRule](ForgeRule) instance, perfect to chain calls

`fun <T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> withFactory(clazz: `[`Class`](https://docs.oracle.com/javase/6/docs/api/java/lang/Class.html)`<T>, forgeryFactory: ForgeryFactory<T>): `[`ForgeRule`](ForgeRule)

Adds a factory to the forge. This is the best way to extend a forge and provides means to
create custom forgeries.

##### Parameters

`T` - the type the [ForgeryFactory](ForgeryFactory) will be able to forge

`clazz` - the class of type T

`forgeryFactory` - the factory to be used

**Return**
the same [ForgeRule](ForgeRule) instance, perfect to chain calls

