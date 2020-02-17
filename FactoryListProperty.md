
`class FactoryListProperty<T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> : `[`ForgeryProperty`](ForgeryProperty)`<`[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<T>>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random list of object with a factory provided to the forge.

### Parameters

`T` - the type of the object to forge

`clazz` - the class of the type to be forged

## Constructors

### &lt;init&gt;

`FactoryListProperty(clazz: `[`Class`](https://docs.oracle.com/javase/6/docs/api/java/lang/Class.html)`<T>)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random list of object with a factory provided to the forge.

##### Parameters

`T` - the type of the object to forge

`clazz` - the class of the type to be forged
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<T>`

**Inheritdoc**

## Companion Object Functions

### factoryListForgery

`fun <reified T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> factoryListForgery(): `[`ForgeryProperty`](ForgeryProperty)`<`[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<T>>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random list of object with a factory provided to the [Forge](Forge).

##### Parameters

`T` - the type of the object to forge
