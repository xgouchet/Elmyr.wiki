
`class BooleanProperty : `[`ForgeryProperty`](ForgeryProperty)`<`[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random boolean with a given probability of being true.

### Parameters

`probability` - the probability the boolean will be true (default 0.5f)

## Constructors

### &lt;init&gt;

`BooleanProperty(probability: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Forge.HALF_PROBABILITY)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random boolean with a given probability of being true.

##### Parameters

`probability` - the probability the boolean will be true (default 0.5f)
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

**Inheritdoc**

## Companion Object Functions

### booleanForgery

`fun booleanForgery(probability: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Forge.HALF_PROBABILITY): `[`ForgeryProperty`](ForgeryProperty)`<`[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random boolean with the given probability of being true.

##### Parameters

`probability` - the probability the boolean will be true (default 0.5f)
