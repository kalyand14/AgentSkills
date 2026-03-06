# Testing Complexity — Android Anti-Patterns

## The Verify Pattern (Goal State)

A well-designed Android layer allows tests like this:

```kotlin
@Test
fun `when load called, repository is invoked and state is Success`() = runTest {
    // Arrange
    val product = Product(id = "1", name = "Widget")
    whenever(productRepository.getProduct("1")).thenReturn(Result.success(product))

    // Act
    viewModel.handleIntent(ProductIntent.Load("1"))
    advanceUntilIdle()

    // Assert — VERIFY the collaborator was called
    verify(productRepository).getProduct("1")
    // Assert — verify state
    assertThat(viewModel.state.value).isEqualTo(ProductState.Success(product))
}
```

This is only possible when:
1. Repository is behind an **interface** (can be mocked)
2. Handlers (ErrorHandler, CacheHandler, PerfHandler) are **injected** (can be verified)
3. ViewModel uses **TestDispatcher** (coroutines are controlled)
4. No Android SDK classes leak into ViewModel

---

## Anti-Pattern: Constructor Creates Dependencies

```kotlin
// ❌ Untestable — no way to inject a fake
class SearchViewModel : ViewModel() {
    private val repo = SearchRepository(ApiClient.instance)
}

// ✅ Testable
class SearchViewModel(
    private val repo: SearchRepository,  // interface
    private val errorHandler: ErrorHandler
) : ViewModel()
```

---

## Anti-Pattern: No Repository Interface

```kotlin
// ❌ Can't mock — concrete class
class ProductViewModel(private val repo: ProductRepositoryImpl) : ViewModel()

// ✅ Can mock — program to interface
interface ProductRepository { suspend fun getProduct(id: String): Result<Product> }
class ProductRepositoryImpl(...) : ProductRepository { ... }
class ProductViewModel(private val repo: ProductRepository) : ViewModel()
```
Test: `val repo = mock<ProductRepository>()`

---

## Anti-Pattern: Missing Handler Abstractions

Without handler interfaces, cross-cutting concerns (errors, performance, caching) are untestable.

```kotlin
// ❌ ErrorHandler not injected → can't verify error tracking
class OrderViewModel : ViewModel() {
    fun placeOrder() = viewModelScope.launch {
        try { ... } catch (e: Exception) {
            Firebase.crashlytics.recordException(e)  // hardcoded, unverifiable
        }
    }
}

// ✅ With injected ErrorHandler
interface ErrorHandler { fun handle(throwable: Throwable, context: String) }

class OrderViewModel(
    private val placeOrderUseCase: PlaceOrderUseCase,
    private val errorHandler: ErrorHandler
) : ViewModel() {
    fun placeOrder() = viewModelScope.launch {
        placeOrderUseCase().onFailure { errorHandler.handle(it, "placeOrder") }
    }
}

// Test
verify(errorHandler).handle(any(), eq("placeOrder"))
```

---

## Anti-Pattern: Context Leak Into Domain

```kotlin
// ❌ UseCase is untestable without Robolectric / instrumentation
class ValidateAddressUseCase(private val context: Context) {
    fun execute(zip: String) = context.getString(R.string.invalid_zip) // ← Android dep
}

// ✅ Pure domain
class ValidateAddressUseCase(private val messages: ValidationMessages) {
    fun execute(zip: String): ValidationResult { ... }
}
interface ValidationMessages { val invalidZip: String }
```

---

## Anti-Pattern: No Coroutine Scope Injection

```kotlin
// ❌ Uses real dispatcher — tests are timing-dependent
class SyncViewModel : ViewModel() {
    init { viewModelScope.launch(Dispatchers.IO) { sync() } }
}

// ✅ Dispatcher injected
class SyncViewModel(
    private val syncUseCase: SyncUseCase,
    private val dispatcher: CoroutineDispatcher = Dispatchers.IO
) : ViewModel() {
    init { viewModelScope.launch(dispatcher) { syncUseCase() } }
}

// Test
val testDispatcher = UnconfinedTestDispatcher()
val vm = SyncViewModel(fakeSyncUseCase, testDispatcher)
advanceUntilIdle()
verify(fakeSyncUseCase).invoke()
```

---

## Anti-Pattern: GlobalScope / Fire-and-Forget

```kotlin
// ❌ Escapes test control, can't be cancelled
GlobalScope.launch { repository.sync() }

// ✅ Tied to ViewModel lifecycle and test scope
viewModelScope.launch { repository.sync() }
```

---

## Testability Scorecard

| Pattern | Testable? | Fix |
|---|---|---|
| Repo behind interface | ✅ Yes | — |
| Repo is concrete class | ❌ No | Add interface |
| ErrorHandler injected | ✅ Yes | — |
| Crashlytics called directly | ❌ No | Wrap in ErrorHandler |
| Dispatcher injected | ✅ Yes | — |
| Dispatchers.IO hardcoded | ❌ No | Inject CoroutineDispatcher |
| Context in UseCase | ❌ No | Extract to interface |
| UseCase is pure Kotlin | ✅ Yes | — |
