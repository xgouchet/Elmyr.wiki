
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class AdvancedForgery`

Mark a field, property or method parameter as an advanced forgery.

Advanced allow you to provide a list of ways the forgery can be created.
Only one of each parameter can be provided.

### Parameters

`string` - describes all the way a String can be forged

`int` - describes all the way a Int can be forged

`long` - describes all the way a Long can be forged

`float` - describes all the way a Float can be forged

`double` - describes all the way a Double can be forged

`map` - describes all the way a Map can be forged

`pair` - describes all the way a Pair can be forged

## Constructors

### &lt;init&gt;

`AdvancedForgery(string: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`StringForgery`](StringForgery)`> = emptyArray(), int: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`IntForgery`](IntForgery)`> = emptyArray(), long: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`LongForgery`](LongForgery)`> = emptyArray(), float: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`FloatForgery`](FloatForgery)`> = emptyArray(), double: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`DoubleForgery`](DoubleForgery)`> = emptyArray(), map: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`MapForgery`](MapForgery)`> = emptyArray(), pair: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`PairForgery`](PairForgery)`> = emptyArray())`

Mark a field, property or method parameter as an advanced forgery.

Advanced allow you to provide a list of ways the forgery can be created.
Only one of each parameter can be provided.

##### Parameters

`string` - describes all the way a String can be forged

`int` - describes all the way a Int can be forged

`long` - describes all the way a Long can be forged

`float` - describes all the way a Float can be forged

`double` - describes all the way a Double can be forged

`map` - describes all the way a Map can be forged

`pair` - describes all the way a Pair can be forged
## Properties

### double

`val double: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`DoubleForgery`](DoubleForgery)`>`

describes all the way a Double can be forged


### float

`val float: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`FloatForgery`](FloatForgery)`>`

describes all the way a Float can be forged


### int

`val int: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`IntForgery`](IntForgery)`>`

describes all the way a Int can be forged


### long

`val long: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`LongForgery`](LongForgery)`>`

describes all the way a Long can be forged


### map

`val map: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`MapForgery`](MapForgery)`>`

describes all the way a Map can be forged


### pair

`val pair: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`PairForgery`](PairForgery)`>`

describes all the way a Pair can be forged


### string

`val string: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`StringForgery`](StringForgery)`>`

describes all the way a String can be forged

