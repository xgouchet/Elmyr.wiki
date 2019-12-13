
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class LongForgery`

Mark a field, property or method parameter as a primitive long forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

### Parameters

`min` - the minimum value (inclusive), default = [Long.MIN_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/-companion/-m-i-n_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Long.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution

## Constructors

### &lt;init&gt;

`LongForgery(min: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = Long.MIN_VALUE, max: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = Long.MAX_VALUE, mean: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = 0, standardDeviation: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = -1)`

Mark a field, property or method parameter as a primitive long forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

##### Parameters

`min` - the minimum value (inclusive), default = [Long.MIN_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/-companion/-m-i-n_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Long.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution
## Properties

### max

`val max: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

the maximum value (exclusive), default = [Long.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/-companion/-m-a-x_-v-a-l-u-e.html)


### mean

`val mean: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

the mean value of the distribution


### min

`val min: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

the minimum value (inclusive), default = [Long.MIN_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/-companion/-m-i-n_-v-a-l-u-e.html)


### standardDeviation

`val standardDeviation: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

the standard deviation value of the distribution

