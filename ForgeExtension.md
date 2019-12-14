
`class ForgeExtension : BeforeAllCallback, BeforeEachCallback, BeforeTestExecutionCallback, TestExecutionExceptionHandler, ParameterResolver`

A JUnit Jupiter extension that can inject forgeries in the test class's fields/properties/method
parameters (when annotated with [Forgery](Forgery)). It can also inject a [Forge](Forge) instance in test methods
without the need to annotate it.

**See Also**

[Forgery](Forgery)

[Forge](Forge)

## Constructors

### &lt;init&gt;

`ForgeExtension()`

A JUnit Jupiter extension that can inject forgeries in the test class's fields/properties/method
parameters (when annotated with [Forgery](Forgery)). It can also inject a [Forge](Forge) instance in test methods
without the need to annotate it.

**See Also**

[Forgery](Forgery)

[Forge](Forge)

## Functions

### beforeAll

`fun beforeAll(context: ExtensionContext): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**


### beforeEach

`fun beforeEach(context: ExtensionContext): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**


### beforeTestExecution

`fun beforeTestExecution(context: ExtensionContext): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**


### handleTestExecutionException

`fun handleTestExecutionException(context: ExtensionContext, throwable: `[`Throwable`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-throwable/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**


### resolveParameter

`fun resolveParameter(parameterContext: ParameterContext, extensionContext: ExtensionContext): `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`?`

**Inheritdoc**


### supportsParameter

`fun supportsParameter(parameterContext: ParameterContext, extensionContext: ExtensionContext): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

**Inheritdoc**

