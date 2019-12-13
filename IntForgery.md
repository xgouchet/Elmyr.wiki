
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class IntForgery`

Mark a field, property or method parameter as a primitive integer forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

### Parameters

`min` - the minimum value (inclusive), default = [Int.MIN_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/-companion/-m-i-n_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Int.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution

## Constructors

### &lt;init&gt;

`IntForgery(min: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Int.MIN_VALUE, max: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = Int.MAX_VALUE, mean: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = 0, standardDeviation: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = -1)`

Mark a field, property or method parameter as a primitive integer forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

##### Parameters

`min` - the minimum value (inclusive), default = [Int.MIN_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/-companion/-m-i-n_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Int.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution
## Properties

### max

`val max: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

the maximum value (exclusive), default = [Int.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/-companion/-m-a-x_-v-a-l-u-e.html)


### mean

`val mean: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

the mean value of the distribution


### min

`val min: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

the minimum value (inclusive), default = [Int.MIN_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/-companion/-m-i-n_-v-a-l-u-e.html)


### standardDeviation

`val standardDeviation: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

the standard deviation value of the distribution

