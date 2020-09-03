
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class ~~RegexForgery~~`
**Deprecated:** Regex based string forgery can now be created using the StringForgery annotation

Mark a field, property or method parameter as a Regex based String forgery.

### Parameters

`value` - the regex pattern to match.

**Deprecated**
Regex based string forgery can now be created using the StringForgery annotation

**See Also**

[StringForgery](StringForgery)

## Constructors

### &lt;init&gt;

`RegexForgery(value: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`)`

Mark a field, property or method parameter as a Regex based String forgery.

##### Parameters

`value` - the regex pattern to match.

**Deprecated**
Regex based string forgery can now be created using the StringForgery annotation

**See Also**

[StringForgery](StringForgery)

## Properties

### value

`val value: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

the regex pattern to match.

