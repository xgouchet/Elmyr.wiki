
`class LongProperty : `[`ForgeryProperty`](ForgeryProperty)`<`[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random long within a given range.

### Parameters

`min` - the minimum value (inclusive), default = Long#MIN_VALUE

`max` - the maximum value (exclusive), default = Long#MAX_VALUE

## Constructors

### &lt;init&gt;

`LongProperty(min: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = Long.MIN_VALUE, max: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = Long.MAX_VALUE)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random long within a given range.

##### Parameters

`min` - the minimum value (inclusive), default = Long#MIN_VALUE

`max` - the maximum value (exclusive), default = Long#MAX_VALUE
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

**Inheritdoc**

## Companion Object Functions

### longForgery

`fun longForgery(min: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = Long.MIN_VALUE, max: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = Long.MAX_VALUE): `[`ForgeryProperty`](ForgeryProperty)`<`[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random long within the given range.

##### Parameters

`min` - the minimum value (inclusive), default = Long#MIN_VALUE

`max` - the maximum value (exclusive), default = Long#MAX_VALUE
