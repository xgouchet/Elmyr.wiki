
`class FactorySetProperty<T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> : `[`ForgeryProperty`](ForgeryProperty)`<`[`Set`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)`<T>>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random set of object with a factory provided to the forge.

### Parameters

`T` - the type of the object to forge

`clazz` - the class of the type to be forged

## Constructors

### &lt;init&gt;

`FactorySetProperty(clazz: `[`Class`](https://docs.oracle.com/javase/6/docs/api/java/lang/Class.html)`<T>)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random set of object with a factory provided to the forge.

##### Parameters

`T` - the type of the object to forge

`clazz` - the class of the type to be forged
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`Set`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)`<T>`

**Inheritdoc**

## Companion Object Functions

### factorySetForgery

`fun <reified T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> factorySetForgery(): `[`ForgeryProperty`](ForgeryProperty)`<`[`Set`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-set/index.html)`<T>>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random set of object with a factory provided to the [Forge](Forge).

##### Parameters

`T` - the type of the object to forge
