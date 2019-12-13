
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class FloatForgery`

Mark a field, property or method parameter as a primitive float forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

### Parameters

`min` - the minimum value (inclusive), default = -[Float.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/-companion/-m-a-x_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Float.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution

## Constructors

### &lt;init&gt;

`FloatForgery(min: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = -java.lang.Float.MAX_VALUE, max: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = java.lang.Float.MAX_VALUE, mean: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = 0f, standardDeviation: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)` = java.lang.Float.NaN)`

Mark a field, property or method parameter as a primitive float forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

##### Parameters

`min` - the minimum value (inclusive), default = -[Float.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/-companion/-m-a-x_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Float.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution
## Properties

### max

`val max: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

the maximum value (exclusive), default = [Float.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/-companion/-m-a-x_-v-a-l-u-e.html)


### mean

`val mean: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

the mean value of the distribution


### min

`val min: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

the minimum value (inclusive), default = -[Float.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/-companion/-m-a-x_-v-a-l-u-e.html)


### standardDeviation

`val standardDeviation: `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)

the standard deviation value of the distribution

