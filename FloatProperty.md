
`class FloatProperty : `[`ForgeryProperty`](ForgeryProperty)`<`[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random float within a given range.

### Parameters

`min` - the minimum value (inclusive), default = -Float#MAX_VALUE

`max` - the maximum value (exclusive), default = Float#MAX_VALUE

## Constructors

### &lt;init&gt;

`FloatProperty(min: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = -Float.MAX_VALUE, max: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Float.MAX_VALUE)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random float within a given range.

##### Parameters

`min` - the minimum value (inclusive), default = -Float#MAX_VALUE

`max` - the maximum value (exclusive), default = Float#MAX_VALUE
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

**Inheritdoc**

## Companion Object Functions

### floatForgery

`fun floatForgery(min: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = -Float.MAX_VALUE, max: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = Float.MAX_VALUE): `[`ForgeryProperty`](ForgeryProperty)`<`[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random float within the given range.

##### Parameters

`min` - the minimum value (inclusive), default = -Float#MAX_VALUE

`max` - the maximum value (exclusive), default = Float#MAX_VALUE
