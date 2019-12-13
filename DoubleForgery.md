
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class DoubleForgery`

Mark a field, property or method parameter as a primitive double forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

### Parameters

`min` - the minimum value (inclusive), default = -[Double.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/-companion/-m-a-x_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Double.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution

## Constructors

### &lt;init&gt;

`DoubleForgery(min: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = -java.lang.Double.MAX_VALUE, max: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = java.lang.Double.MAX_VALUE, mean: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = 0.0, standardDeviation: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)` = java.lang.Double.NaN)`

Mark a field, property or method parameter as a primitive double forgery.
You can only specify the `min` and `max` parameters, or the `mean` and `standardDeviation` parameters.

##### Parameters

`min` - the minimum value (inclusive), default = -[Double.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/-companion/-m-a-x_-v-a-l-u-e.html)

`max` - the maximum value (exclusive), default = [Double.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/-companion/-m-a-x_-v-a-l-u-e.html)

`mean` - the mean value of the distribution

`standardDeviation` - the standard deviation value of the distribution
## Properties

### max

`val max: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)

the maximum value (exclusive), default = [Double.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/-companion/-m-a-x_-v-a-l-u-e.html)


### mean

`val mean: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)

the mean value of the distribution


### min

`val min: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)

the minimum value (inclusive), default = -[Double.MAX_VALUE](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/-companion/-m-a-x_-v-a-l-u-e.html)


### standardDeviation

`val standardDeviation: `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)

the standard deviation value of the distribution

