
`class IntProperty : `[`ForgeryProperty`](ForgeryProperty)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random int within a given range.

### Parameters

`min` - the minimum value (inclusive), default = Int#MIN_VALUE

`max` - the maximum value (exclusive), default = Int#MAX_VALUE

## Constructors

### &lt;init&gt;

`IntProperty(min: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Int.MIN_VALUE, max: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Int.MAX_VALUE)`

This class implements a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html), forging a random int within a given range.

##### Parameters

`min` - the minimum value (inclusive), default = Int#MIN_VALUE

`max` - the maximum value (exclusive), default = Int#MAX_VALUE
## Functions

### getForgery

`fun getForgery(forge: `[`Forge`](Forge)`): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

**Inheritdoc**

## Companion Object Functions

### intForgery

`fun intForgery(min: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Int.MIN_VALUE, max: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Int.MAX_VALUE): `[`ForgeryProperty`](ForgeryProperty)`<`[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`>`

Creates a [ReadOnlyProperty](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.properties/-read-only-property/index.html) that will forge a random int within the given range.

##### Parameters

`min` - the minimum value (inclusive), default = Int#MIN_VALUE

`max` - the maximum value (exclusive), default = Int#MAX_VALUE
