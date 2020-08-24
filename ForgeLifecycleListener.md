
`class ForgeLifecycleListener : LifecycleListener`

A Spek [LifecycleListener](LifecycleListener) used to synchronize your [Forge](Forge) instance with Spek.

### Parameters

`forge` - the [Forge](Forge) instance to keep synced with Spek scopes

`seeds` - the seeds map (provide a specific seed for each scope in your Spek class)

## Constructors

### &lt;init&gt;

`ForgeLifecycleListener(forge: Forge, seeds: `[`Map`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`>)`

A Spek [LifecycleListener](LifecycleListener) used to synchronize your [Forge](Forge) instance with Spek.

##### Parameters

`forge` - the [Forge](Forge) instance to keep synced with Spek scopes

`seeds` - the seeds map (provide a specific seed for each scope in your Spek class)
## Functions

### afterExecuteTest

`fun afterExecuteTest(test: TestScope, result: ExecutionResult): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**


### beforeExecuteGroup

`fun beforeExecuteGroup(group: GroupScope): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**


### beforeExecuteTest

`fun beforeExecuteTest(test: TestScope): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)

**Inheritdoc**

