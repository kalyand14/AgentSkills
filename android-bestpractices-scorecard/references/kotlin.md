# Kotlin Idioms — Best Practices Reference

## Scope Functions

Use the right scope function for the right job:

| Function | Receiver | Returns | Use when |
|---|---|---|---|
| `let` | `it` | lambda result | Nullable checks, transforming a value |
| `run` | `this` | lambda result | Object config + computing result |
| `apply` | `this` | receiver | Object initialization / builder |
| `also` | `it` | receiver | Side effects (logging, debugging) |
| `with` | `this` | lambda result | Calling multiple methods on non-null object |

```kotlin
// ❌ Wrong scope function
val result = user.also { it.name.uppercase() }  // also returns receiver, result is user not string

// ✅ Correct
val result = user.let { it.name.uppercase() }   // let returns lambda result

// ✅ apply for initialization
val dialog = AlertDialog.Builder(context).apply {
    setTitle("Confirm")
    setMessage("Are you sure?")
    setPositiveButton("Yes") { _, _ -> onConfirm() }
}.create()
```

---

## Sealed Classes for State/Result

```kotlin
// ❌ Stringly-typed state
data class UiState(
    val isLoading: Boolean,
    val data: List<Item>?,
    val error: String?,
    val isEmpty: Boolean
)
// When is data null? When isLoading? When error? Hard to reason about.

// ✅ Sealed state — exhaustive, self-documenting
sealed interface UiState {
    object Loading : UiState
    object Empty : UiState
    data class Success(val items: List<Item>) : UiState
    data class Error(val message: String, val retryable: Boolean) : UiState
}

// Compiler enforces exhaustiveness
when (state) {
    is UiState.Loading -> showSpinner()
    is UiState.Empty   -> showEmptyView()
    is UiState.Success -> showItems(state.items)
    is UiState.Error   -> showError(state.message)
    // No else needed — sealed = compiler checked
}
```

---

## Data Classes

```kotlin
// ❌ Data class with logic — violates single responsibility
data class User(val id: String, val name: String, val email: String) {
    fun isValidEmail() = email.contains("@")
    fun displayName() = name.trim().uppercase()
}

// ✅ Pure data class + extension functions
data class User(val id: String, val name: String, val email: String)

fun User.isValidEmail() = email.contains("@")
fun User.displayName() = name.trim().uppercase()
```

---

## val over var

```kotlin
// ❌ Unnecessary mutability
var items = emptyList<Item>()
items = fetchItems()

// ✅ Immutable by default
val items = fetchItems()

// In classes — expose immutable, mutate internally
class CartViewModel : ViewModel() {
    private val _items = MutableStateFlow<List<Item>>(emptyList())
    val items: StateFlow<List<Item>> = _items.asStateFlow()  // immutable outside
}
```

---

## Extension Functions

```kotlin
// ❌ Utility class anti-pattern
object StringUtils {
    fun capitalizeWords(s: String): String { ... }
    fun isValidEmail(s: String): Boolean { ... }
}
// Used as: StringUtils.capitalizeWords(user.name)

// ✅ Extension functions
fun String.capitalizeWords(): String { ... }
fun String.isValidEmail(): Boolean { ... }
// Used as: user.name.capitalizeWords()
```

---

## Exhaustive when on Sealed Types

```kotlin
// ❌ else branch swallows new states silently
when (result) {
    is Result.Success -> handle(result.data)
    else -> showError()  // new Result.Loading would silently hit else
}

// ✅ Exhaustive — new states cause compile error
when (result) {
    is Result.Success -> handle(result.data)
    is Result.Error   -> showError(result.message)
    is Result.Loading -> showSpinner()
}

// Utility to force exhaustiveness as expression
val Unit = when (result) {
    is Result.Success -> handle(result.data)
    is Result.Error   -> showError(result.message)
    is Result.Loading -> showSpinner()
}
```

---

## typealias for Complex Types

```kotlin
// ❌ Hard to read
fun setCallback(callback: (String, Int, Boolean) -> Result<Unit, Error>) { }

// ✅ Named type
typealias SubmitCallback = (input: String, retries: Int, silent: Boolean) -> Result<Unit, Error>
fun setCallback(callback: SubmitCallback) { }
```

---

## No Unnecessary !!

```kotlin
// ❌ Force unwrap = deferred NullPointerException
val name = user!!.profile!!.displayName!!

// ✅ Safe call chain
val name = user?.profile?.displayName ?: "Unknown"

// ✅ requireNotNull at validated boundary
fun processUser(userId: String) {
    val user = repository.find(userId)
    requireNotNull(user) { "User $userId must exist at this point" }
    // user is smart-cast to non-null below
}
```
