Rules of [detekt-rules-compose](https://github.com/appKODE/detekt-rules-compose), described as of version 2.1.2.

| Rule | Active by default | Needs type resolution |
|---|---|---|
| [`ReusedModifierInstance`](#rule-reusedmodifierinstance) | yes | yes |
| [`UnnecessaryEventHandlerParameter`](#rule-unnecessaryeventhandlerparameter) | yes | yes |
| [`ComposableEventParameterNaming`](#rule-composableeventparameternaming) | no | no |
| [`ComposableParametersOrdering`](#rule-composableparametersordering) | yes | no |
| [`ModifierDefaultValue`](#rule-modifierdefaultvalue) | yes | no |
| [`MissingModifierDefaultValue`](#rule-missingmodifierdefaultvalue) | yes | no |
| [`ModifierHeightWithText`](#rule-modifierheightwithtext) | yes | no |
| [`PublicComposablePreview`](#rule-publiccomposablepreview) | yes | no |
| [`TopLevelComposableFunctions`](#rule-toplevelcomposablefunctions) | no | no |
| [`ComposableFunctionName`](#rule-composablefunctionname) | yes | no |
| [`ConditionCouldBeLifted`](#rule-conditioncouldbelifted) | no | yes |
| [`UnnecessaryLayoutWrapper`](#rule-unnecessarylayoutwrapper) | no | no |

"Active by default" is the state in the configuration bundled with the rule set; every rule can be turned on or off
in your `detekt-config.yml`. Rules which need type resolution only run when detekt has it
([detekt 1](https://detekt.dev/docs/gettingstarted/type-resolution), `--analysis-mode full` on detekt 2).

The rule ids, options and behaviour are the same in both artifacts, `ru.kode:detekt-rules-compose` (detekt 1) and
`ru.kode:detekt-rules-compose-detekt2` (detekt 2).

## Rule `ReusedModifierInstance`

Active by default. Needs type resolution.

Finds usages of the `modifier` parameter on non-top-level children of a composable function. This tends to happen during refactorings and often leads to incorrect rendering of a composable.

For example, imagine that `Column` here used to be a top composable, but then it got wrapped by the `Row`. But the `modifier` parameter was moved along with it and is now applied to the wrong composable:

```kotlin
@Composable
fun MyComposable(modifier: Modifier) {
  Row(modifier = Modifier.padding(30.dp)) {
    Column(modifier = modifier.padding(20.dp)) {
    }
  }
}

@Composable
fun Content() {
  MyComposable(modifier = Modifier.background(color = Color.Green))
}
```

This should be fixed by using `modifier` parameter on the `Row` instead:

```kotlin
@Composable
fun MyComposable(modifier: Modifier) {
  Row(modifier = modifier.height(30.dp)) {
    Column(modifier = Modifier.padding(20.dp)) {
    }
  }
}
```

A name which only shadows the parameter (a lambda or local function parameter, a local `val` not derived from the parameter, a loop variable and so on) is not mistaken for it.

## Rule `UnnecessaryEventHandlerParameter`

Active by default. Needs type resolution.

Suggests hoisting event argument passing to the upper level which often simplifies individual composable components. This makes individual components less coupled to the structure of their parameters and leaves that to the parent, which in turn often leads to simplification of a composable.

For example here the `PrettyButton` is unnecessary coupled to the structure of `Data` — it extracts `id` field inside the `onClick`:

```kotlin
data class Data(id: Int, title: String)

fun PrettyButton(data: Data, onAction: (Int) -> Unit) {
  Button(onClick = { onAction(data.id) })
}

fun Parent() {
  val data = Data(id = 3, title = "foo")
  PrettyButton(data = data, onAction = { id -> process(id) })
}
```

This "knowledge" of `id` can be moved to the parent which would not only simplify the `PrettyButton` by removing unnecessary lambda wrapper around `onAction` call, but this also makes it easier to work with `PrettyButton` later, during refactorings. Here the `data.id` is hoisted into the parent:

```kotlin
fun PrettyButton(data: Data, onAction: () -> Unit) {
  Button(onClick = onAction)
}

fun Parent() {
  val data = Data(id = 3, title = "foo")
  PrettyButton(data = data, onAction = { process(data.id) })
}
```

### Constant arguments

A constant argument is reported for the same reason, the parent already knows it. A constant is a literal, a string without templates, a Kotlin `const val`, an enum entry or an object:

```kotlin
fun Toolbar(onUserIntent: (Intent) -> Unit) {
  IconButton(onClick = { onUserIntent(Intent.Back) }) // ❌ should be onBack: () -> Unit
}
```

Set `reportConstantArguments: false` to turn this part off.

### When an argument is reported

An argument is reported only when the parent could really supply it:

- every call of the handler (`onAction(...)`, `onAction.invoke(...)` or `onAction?.invoke(...)`) passes the same expression at that position. When the calls disagree, the argument is what tells them apart, and nothing is reported:

  ```kotlin
  fun Item(id: String, position: Int, visible: Boolean, onShown: (Any, Int) -> Unit) {
    onShown(id, position)
    onShown(visible, 0) // ✅ different arguments, not reported
  }

  fun Switch(onCheckedChange: (Boolean) -> Unit) {
    onCheckedChange(true)
    onCheckedChange(false) // ✅ different constants, not reported
  }
  ```
- the handler is not used in any other way, for example passed on as a value (`Child(onClick = onClick)`): its type is then dictated by that other user. A comparison with `null` does not count as such a use.

There is one finding per handler for state arguments and one for constants, each lists everything that can be moved.

A function which only shares its name with the handler, like an extension `Modifier.onShown(...)` called inside a composable with an `onShown` parameter, is not a call of the handler and is not reported.

```
UnnecessaryEventHandlerParameter:
  active: true
  reportConstantArguments: true
```

## Rule `ComposableEventParameterNaming`

Not active by default.

Ensures that all event handler parameters of composable functions are named in the same Compose-like style, i.e. they have `on` prefix and do not use past tense.

This rule suggests naming improvements

```kotlin
fun Button(click: () -> Unit) // ❌ wrong: missing "on"
fun Button(onClick: () -> Unit) // ✅ correct

fun Box(scroll: () -> Unit) // ❌ wrong: missing "on"
fun Box(onScroll: () -> Unit) // ✅ correct

fun Box(onScrolled: () -> Unit) // ❌ wrong: using past tense
fun Box(onScroll: () -> Unit) // ✅ correct
```

## Rule `ComposableParametersOrdering`

Active by default.

Checks that parameters of Composable functions have a correct order:

1. Required parameters come first
2. Optional parameters come after required, the `modifier` parameter first among them
3. Slots named in `trailingSlotNames` (`content` by default) come last, so they can be passed as a trailing lambda

Non-compliant:

```kotlin
Header(
  title: String,
  enabled: Boolean = false,
  description: String,
)
```

Compliant:

```kotlin
Header(
  title: String,
  description: String,
  enabled: Boolean = false,
)
```

### Position of `modifier`

`modifier` must be the first parameter after the required ones and before the other optional ones (this used to be a separate rule, `ModifierParameterPosition`):

```kotlin
@Composable
fun Button(
  modifier: Modifier = Modifier,
  text: String,
  onClick: () -> Unit,
  arrangement: Arrangement = Vertical,
)
```
Should be replaced with:
```kotlin
@Composable
fun Button(
  text: String,
  onClick: () -> Unit,
  modifier: Modifier = Modifier,
  arrangement: Arrangement = Vertical,
)
```

**Rationale**: this would allow one to write a short form
```kotlin
Button("Continue", onClick = { ... })
Title("Hello")
```
otherwise it would be required to always use named parameters
```kotlin
Button(text = "Continue", onClick = { ... })
Title(text = "Hello")
```
Google's `androidx.compose.material` composables follow this convention.

### Slots and trailing lambdas

Composable slots are not forced to the end: a required slot can stay among the required parameters and an optional one among the optional parameters, as in Material's `TextField` and `AlertDialog`. Two things are checked instead:

- a slot named in `trailingSlotNames` must be the last parameter
- after the first optional parameter only the last parameter may be a required composable slot

```kotlin
@Composable
fun Card(title: String, content: @Composable () -> Unit, footer: @Composable () -> Unit) // ❌ "content" should be last

@Composable
fun Card(modifier: Modifier = Modifier, icon: @Composable () -> Unit, label: @Composable () -> Unit) // ❌ "icon" is required but can't be a trailing lambda

@Composable
fun Card(
  title: String,
  icon: @Composable () -> Unit,
  modifier: Modifier = Modifier,
  footer: (@Composable () -> Unit)? = null,
  content: @Composable () -> Unit,
) // ✅
```

Lambdas at the end of the parameter list may follow the optional parameters. By default this includes required event handlers:

```kotlin
@Composable
fun Item(id: String, modifier: Modifier = Modifier, onClick: () -> Unit) // ✅ by default
```

With `allowTrailingEventHandlers: false` such a handler is reported and should be moved to the required parameters (`id: String, onClick: () -> Unit, modifier: Modifier = Modifier`). An event handler here is a non-composable lambda without a receiver which returns `Unit`. Lambdas with a receiver (`content: LazyListScope.() -> Unit`), lambdas returning a value (`key: (Int) -> Any`), handlers with a default value and parameters named in `trailingSlotNames` are not reported.

With `allowTrailingLambdas: false` the same applies to every required non-composable lambda, event handlers included: `validator: (String) -> Boolean` or `onDraw: DrawScope.() -> Unit` after optional parameters is reported too. Parameters named in `trailingSlotNames` are still not reported, so add the names of DSL builder lambdas which should stay last (like `content: LazyListScope.() -> Unit`) there.

### Functions which are not checked

Overriding and `actual` functions are skipped: their order is dictated by the overridden or `expect` declaration, which is checked itself.

```
ComposableParametersOrdering:
  active: true
  trailingSlotNames: [ 'content' ]
  allowTrailingEventHandlers: true
  allowTrailingLambdas: true
```

## Rule `ModifierDefaultValue`

Active by default.

Checks that the `modifier` parameter of a `Composable` function has the correct default value.

Using a default value other than `Modifier` can lead to various non-obvious issues and inconveniences.

Non-compliant:

```kotlin
fun Content(modifier: Modifier = Modifier.fillMaxSize()) {
  Text("Greetings", modifier) // fillMaxSize will be ignored here
}
```

Compliant:

```kotlin
fun Content(modifier: Modifier = Modifier) {
  Text("Greetings", modifier.fillMaxSize())
}
```

## Rule `MissingModifierDefaultValue`

Active by default.

Checks that the `modifier` parameter of a `Composable` function has a default value.

Non-compliant:

```kotlin
fun Content(modifier: Modifier) {
  Text("Greetings")
}
```

Compliant:

```kotlin
fun Content(modifier: Modifier = Modifier) {
  Text("Greetings")
}
```

Not reported:

- overriding and `actual` functions, they can't declare default values
- the function of a `fun interface`, for the same reason
- abstract and open functions and functions of interfaces, unless `checkAbstractFunctions: true` is set

`checkAbstractFunctions` is off by default because the Compose compiler accepts default values in abstract composables only from Kotlin language version 2.1 and in open ones from 2.2 (K2 compiler); older setups fail to compile such code. Turn it on if your project is past these versions:

```kotlin
interface Screen {
  @Composable
  fun Content(modifier: Modifier) // ❌ with checkAbstractFunctions: true
}
```

```
MissingModifierDefaultValue:
  active: true
  checkAbstractFunctions: false
```

## Rule `ModifierHeightWithText`

Active by default.

Suggests using `Modifier.heightIn()` instead of `Modifier.height()` on a layouts which have `Text` children, so that if the text turns out to be long and would overflow and wrap, layout will not cut it off

```kotlin
Row(modifier = Modifier.height(24.dp)) {
  Text("hello")
}
```
with
```kotlin
Row(modifier = Modifier.heightIn(min = 24.dp)) {
  Text("hello")
}
```

`height(IntrinsicSize.Min)` and `height(IntrinsicSize.Max)` size the layout to its content and can't clip the text, so they are not reported.

## Rule `PublicComposablePreview`

Active by default.

Finds and reports composable previews which are not marked as `private`

## Rule `TopLevelComposableFunctions`

Not active by default.

Checks that composable function is defined as a top-level function.

Non-compliant code would look like this:

```kotlin
interface Screen {
  @Composable
  fun Content(modifier: Modifier = Modifier)
}

class ScreenImpl : Screen {
  @Composable
  override fun Content(modifier: Modifier) {
    Text("Greetings", modifier.fillMaxSize())
  }
}
```

And the compliant code is to have a top-level composable function:

```kotlin
fun ScreenContent(modifier: Modifier = Modifier) {
  Text("Greetings", modifier.fillMaxSize())
}
```

Two options relax the rule:

- `allowInObjects: true` permits composable functions in `object`s
- `allowInInterfaces: true` permits composable functions declared in `interface`s (for example a composable provided by another module through DI)

Composable functions in classes are always reported.

```
TopLevelComposableFunctions:
  active: true
  allowInObjects: false
  allowInInterfaces: false
```

## Rule `ComposableFunctionName`

Active by default.

The `@Composable` functions that return Unit should start with upper-case while the ones that return a value should
start with lower case.

Examples of compliant and non-compliant code are given below.

Non-compliant:
```kotlin
@Composable
fun button() {
  …
}
```
Correct:
```kotlin
@Composable
fun Button() {
  …
}
```

Non-compliant:
```kotlin
@Composable
fun Value(): Int = …
```

Compliant:
```kotlin
@Composable
fun value(): Int = …
```

See also: [Compose API guidelines](https://github.com/androidx/androidx/blob/androidx-main/compose/docs/compose-api-guidelines.md#naming-unit-composable-functions-as-entities).

## Rule `ConditionCouldBeLifted`

Not active by default. Needs type resolution.

Reports cases where a Compose layout contains a single conditional expression which could be "lifted" out of it.

For example in this code the `if`-condition could be moved outside of `Column` without any problems and this could potentially result in snappier rendering due to less composables having to be accounted for and/or recomposed:
```kotlin
Column {
  if(condition) {
    Row()
    Row()
  }
}
```

When moved out:
```kotlin
if(condition) {
  Column {
    Row()
    Row()
  }
}
```

Not reported, because the condition can't be lifted without changing what is shown:

- a condition on a name declared inside the content lambda: its parameters (including the implicit `it`) or a local `val` declared before the `if`

  ```kotlin
  Crossfade(targetState = expanded) { isExpanded ->
    if (isExpanded) { Details() } // ✅ isExpanded exists only inside the lambda
  }
  ```
- a layout which also has a composable call outside the `if`, in any form: `slot?.invoke()`, `slot?.let { it() }`, `items.forEach { Text(it) }`, `repeat(n) { Text() }`, `when (x) { a -> Text() }`

Use `ignoreCallsWithArgumentNames` config option to specify argument names which (when present) will make this rule ignore and skip those calls:

```
// in detekt-config.yaml
ConditionCouldBeLifted:
  active: true
  ignoreCallsWithArgumentNames: [ 'modifier', 'contentAlignment' ]
```

The bundled default is `[ 'modifier' ]`.

## Rule `UnnecessaryLayoutWrapper`

Not active by default.

Reports a `Box`, `Column` or `Row` which has no parameters and only wraps a single `Box`, `Column` or `Row`: such a wrapper usually adds nothing but a layout node, and its child can be used directly.

Non-compliant:

```kotlin
Box {
  Row(modifier = Modifier.padding(16.dp)) {
    Text("hello")
  }
}
```

Compliant:

```kotlin
Row(modifier = Modifier.padding(16.dp)) {
  Text("hello")
}
```

The check is name-based and conservative: the wrapper must have nothing but a trailing content lambda, and the lambda must contain nothing but the child call. Still, removing a wrapper is not always a no-op, which is why the rule is not active by default:

- scope modifiers: a child using `weight`, `align`, `alignBy`, `alignByBaseline` or `matchParentSize` depends on the wrapper's scope and is not reported, but the same modifiers passed through a variable are not detected
- min constraints: the wrapper measures its child with a minimum size of 0; without it the child gets the incoming minimum constraints (for example as the content of a `Surface`) and can be stretched
- name-based matching: project components named `Box`, `Row` or `Column` are matched too
