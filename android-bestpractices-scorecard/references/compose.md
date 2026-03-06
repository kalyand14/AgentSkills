# Jetpack Compose — Best Practices Reference

## State Hoisting

Move state up to the lowest common ancestor that needs it. Split composables into stateful (holds state) and stateless (displays state).

```kotlin
// ❌ Stateful composable — untestable, hard to preview
@Composable
fun SearchBar() {
    var query by remember { mutableStateOf("") }
    TextField(value = query, onValueChange = { query = it })
    // Can't test or preview with different states
}

// ✅ Stateless — state hoisted to caller
@Composable
fun SearchBar(
    query: String,
    onQueryChange: (String) -> Unit,
    modifier: Modifier = Modifier
) {
    TextField(value = query, onValueChange = onQueryChange, modifier = modifier)
}

// Stateful wrapper — one place that owns state
@Composable
fun SearchScreen(viewModel: SearchViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    SearchBar(
        query = state.query,
        onQueryChange = { viewModel.handleIntent(SearchIntent.QueryChanged(it)) }
    )
}
```

---

## No Business Logic in Composables

```kotlin
// ❌ Business logic in Composable
@Composable
fun PriceDisplay(items: List<CartItem>) {
    val total = items.sumOf { it.price * it.quantity }  // calculation
    val discounted = if (total > 100) total * 0.9 else total  // business rule
    Text("$${"%.2f".format(discounted)}")
}

// ✅ Logic in ViewModel / UseCase
@Composable
fun PriceDisplay(total: Double) {   // receives already-computed value
    Text("$${"%.2f".format(total)}")
}
```

---

## remember vs derivedStateOf

```kotlin
// ❌ Recomputes on every recomposition unnecessarily
@Composable
fun ItemList(items: List<Item>, filter: String) {
    val filtered = items.filter { it.name.contains(filter) }  // runs every recompose
    LazyColumn { items(filtered) { ItemRow(it) } }
}

// ✅ derivedStateOf — only recomputes when items or filter actually change
@Composable
fun ItemList(items: List<Item>, filter: String) {
    val filtered by remember(items, filter) {
        derivedStateOf { items.filter { it.name.contains(filter) } }
    }
    LazyColumn { items(filtered) { ItemRow(it) } }
}
```

---

## Side Effect Handlers

| Effect | Use when |
|---|---|
| `LaunchedEffect(key)` | Launch a coroutine tied to composition; re-runs when key changes |
| `DisposableEffect(key)` | Register/unregister listener; cleanup on leave |
| `SideEffect` | Sync Compose state to non-Compose code on every recompose |
| `rememberCoroutineScope` | Launch coroutine in response to user event (button click) |
| `produceState` | Convert non-Compose state (Flow, LiveData) to Compose State |

```kotlin
// ❌ Wrong effect for the job
@Composable
fun Screen(id: String) {
    SideEffect {
        // SideEffect runs on every recompose — expensive if id hasn't changed
        viewModel.loadData(id)
    }
}

// ✅ LaunchedEffect — re-runs only when id changes
@Composable
fun Screen(id: String, viewModel: ScreenViewModel = hiltViewModel()) {
    LaunchedEffect(id) {
        viewModel.loadData(id)
    }
}

// ✅ DisposableEffect for listeners
@Composable
fun LocationTracker(onLocation: (Location) -> Unit) {
    val context = LocalContext.current
    DisposableEffect(Unit) {
        val listener = LocationListener { onLocation(it) }
        locationManager.requestUpdates(listener)
        onDispose { locationManager.removeUpdates(listener) }
    }
}
```

---

## Modifier Chain Order

```kotlin
// ❌ Wrong order — clickable area doesn't include padding
Box(
    modifier = Modifier
        .clickable { }
        .padding(16.dp)
        .size(48.dp)
)

// ✅ Correct — size first, then padding expands tap area, then clickable
Box(
    modifier = Modifier
        .size(48.dp)
        .padding(16.dp)
        .clickable { }
)
```

---

## Avoid ViewModel in Deeply Nested Composables

```kotlin
// ❌ Deep composable depends on ViewModel
@Composable
fun DeepNestedItem(viewModel: ListViewModel = hiltViewModel()) {
    val item = viewModel.selectedItem  // ViewModel injected deep in tree
}

// ✅ Pass data/callbacks down (or use CompositionLocal for rare cases)
@Composable
fun DeepNestedItem(item: Item, onSelect: (Item) -> Unit) {
    // Pure, testable, previable
}
```

---

## Previews

```kotlin
// ❌ No preview — hard to review UI changes in PRs
@Composable
fun UserCard(user: User) { ... }

// ✅ Preview with realistic data
@Preview(showBackground = true, name = "UserCard - Loaded")
@Composable
private fun UserCardPreview() {
    AppTheme {
        UserCard(user = User(id = "1", name = "Kalyan", email = "k@example.com"))
    }
}

@Preview(showBackground = true, name = "UserCard - Long Name")
@Composable
private fun UserCardLongNamePreview() {
    AppTheme {
        UserCard(user = User(id = "2", name = "A Very Long Name That Might Overflow", email = "a@b.com"))
    }
}
```
