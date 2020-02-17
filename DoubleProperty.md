
`class DoubleProperty : `[`ForgeryProperty`](ForgeryProperty)`<`[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random double within a given range.

### Parameters

`min` - the minimum value (inclusive), default = -Double#MAX_VALUE

`max` - the maximum value (exclusive), default = Double#MAX_VALUE

## Constructors

### &lt;init&gt;

`DoubleProperty(min: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = -Double.MAX_VALUE, max: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = Double.MAX_VALUE)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random double within a given range.

##### Parameters

`min` - the minimum value (inclusive), default = -Double#MAX_VALUE

`max` - the maximum value (exclusive), default = Double#MAX_VALUE
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)

**Inheritdoc**

## Companion Object Functions

### doubleForgery

`fun doubleForgery(min: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = -Double.MAX_VALUE, max: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = Double.MAX_VALUE): `[`ForgeryProperty`](ForgeryProperty)`<`[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random double within the given range.

##### Parameters

`min` - the minimum value (inclusive), default = -Double#MAX_VALUE

`max` - the maximum value (exclusive), default = Double#MAX_VALUE
