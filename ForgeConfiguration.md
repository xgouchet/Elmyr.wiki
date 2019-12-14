
`@Testable @Target([AnnotationTarget.CLASS]) @Inherited annotation class ForgeConfiguration`

Annotate a test class to configure the Forgery extension.

### Parameters

`value` - the [ForgeConfigurator](ForgeConfigurator) instance to use (leave empty if not necessary).

`seed` - the seed to reset the [Forge](Forge) for each test.

## Constructors

### &lt;init&gt;

`ForgeConfiguration(value: `[`KClass`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/index.html)`<out ForgeConfigurator> = ForgeConfigurator.NoOp::class, seed: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)` = 0L)`

Annotate a test class to configure the Forgery extension.

##### Parameters

`value` - the [ForgeConfigurator](ForgeConfigurator) instance to use (leave empty if not necessary).

`seed` - the seed to reset the [Forge](Forge) for each test.
## Properties

### seed

`val seed: `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)

the seed to reset the [Forge](Forge) for each test.


### value

`val value: `[`KClass`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.reflect/-k-class/index.html)`<out ForgeConfigurator>`

the [ForgeConfigurator](ForgeConfigurator) instance to use (leave empty if not necessary).

