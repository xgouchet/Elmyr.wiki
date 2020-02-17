
`class NullableProperty<T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> : `[`ForgeryProperty`](ForgeryProperty)`<T?>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random object with a given probability of being null.

### Parameters

`delegate` - the delegate that will forge a non-null random object of the desired type

`probability` - the probability the instance will be null (default 0.5f)

## Constructors

### &lt;init&gt;

`NullableProperty(delegate: `[`ForgeryProperty`](ForgeryProperty)`<T>, probability: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Forge.HALF_PROBABILITY)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random object with a given probability of being null.

##### Parameters

`delegate` - the delegate that will forge a non-null random object of the desired type

`probability` - the probability the instance will be null (default 0.5f)
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): T?`

**Inheritdoc**

## Companion Object Functions

### nullableForgery

`fun <T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> nullableForgery(delegate: `[`ForgeryProperty`](ForgeryProperty)`<T>, probability: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Forge.HALF_PROBABILITY): `[`ReadOnlyProperty`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html)`<`[`ForgeryAware`](ForgeryAware)`, T?>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random object with a given probability of being null.

##### Parameters

`delegate` - the delegate that will forge a non-null random object of the desired type

`probability` - the probability the instance will be null (default 0.5f)`fun <T : `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`> nullableForgery(probability: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Forge.HALF_PROBABILITY, lambda: `[`Forge`](Forge)`.() -> T): `[`ReadOnlyProperty`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html)`<`[`ForgeryAware`](ForgeryAware)`, T?>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random object with a given probability of being null.

##### Parameters

`lambda` - the lambda that will forge a non-null random object of the desired type

`probability` - the probability the instance will be null (default 0.5f)
