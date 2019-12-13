
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class StringForgery`

Mark a field, property or method parameter as a String forgery.

## Constructors

### &lt;init&gt;

`StringForgery(value: `[`StringForgeryType`](../-string-forgery-type/index.md)`, case: `[`Case`](../../fr.xgouchet.elmyr/-case/index.md)` = Case.ANY)`

Mark a field, property or method parameter as a String forgery.

## Properties

### case

`val case: `[`Case`](../../fr.xgouchet.elmyr/-case/index.md)

The case to use.

This will only be used for the following types :
[StringForgeryType.ALPHABETICAL](../-string-forgery-type/-a-l-p-h-a-b-e-t-i-c-a-l.md), [StringForgeryType.ALPHA_NUMERICAL](../-string-forgery-type/-a-l-p-h-a_-n-u-m-e-r-i-c-a-l.md), [StringForgeryType.NUMERICAL](../-string-forgery-type/-n-u-m-e-r-i-c-a-l.md),
[StringForgeryType.HEXADECIMAL](../-string-forgery-type/-h-e-x-a-d-e-c-i-m-a-l.md)


### value

`val value: `[`StringForgeryType`](../-string-forgery-type/index.md)

the [StringForgeryType](../-string-forgery-type/index.md) of String to forge.

