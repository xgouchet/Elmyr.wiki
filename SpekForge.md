### spekForge

`fun Root.spekForge(seeds: `[`Map`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`> = emptyMap(), configurator: ForgeConfigurator? = null): Forge`

Creates a Forge instance for the root [Spek](#) scope, already configured with a [ForgeLifecycleListener](../-forge-lifecycle-listener/index.md).

##### Parameters

`seeds` - a map containing the seeds to reset your test scopes (the key should be the qualified name of
your tests, with each parent group named separated by a "/"; e.g.: "group name/sub group name/test name").

`configurator` - the [ForgeConfigurator](#) instance to use (leave empty if not necessary)