# Coroutines & Flow — Best Practices Reference

## Scope Usage

```kotlin
// ❌ GlobalScope — escapes lifecycle, untestable, leaks
class SyncWorker {
    fun start() = GlobalScope.launch { sync() }
}

// ✅ viewModelScope — cancelled automatically when ViewModel cleared
class SyncViewModel : ViewModel() {
    fun start() = viewModelScope.launch { sync() }
}

// ✅ lifecycleScope — cancelled when lifecycle destroyed
class SyncFragment : Fragment() {
    override fun onViewCreated(...) {
        viewLifecycleOwner.lifecycleScope.launch { sync() }
    }
}
```

---

## StateFlow vs SharedFlow vs Channel

| Type | Replay | Use for |
|---|---|---|
| `StateFlow` | Last value | UI state (always has current value) |
| `SharedFlow(replay=0)` | None | One-shot events (navigation, snackbar) |
| `Channel(BUFFERED)` | Buffered | One-shot events where you need backpressure |

```kotlin
// ✅ Correct patterns
class OrderViewModel : ViewModel() {
    // UI state — always has a value, new collectors get current state
    private val _state = MutableStateFlow(OrderState())
    val state: StateFlow<OrderState> = _state.asStateFlow()

    // One-shot effects — navigation, snackbar (don't replay on rotation)
    private val _effect = Channel<OrderEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()
}

// ❌ Wrong — SharedFlow for UI state means new subscribers miss current value
private val _state = MutableSharedFlow<OrderState>()
```

---

## Dispatcher Usage

```kotlin
// ❌ Hardcoded dispatcher — untestable
class UserRepository {
    suspend fun getUser(id: String) = withContext(Dispatchers.IO) {
        api.getUser(id)
    }
}

// ✅ Injected dispatcher — testable
class UserRepository(
    private val dispatcher: CoroutineDispatcher = Dispatchers.IO
) {
    suspend fun getUser(id: String) = withContext(dispatcher) {
        api.getUser(id)
    }
}

// Test
val repo = UserRepository(dispatcher = UnconfinedTestDispatcher())
```

---

## Exception Handling

```kotlin
// ❌ Unhandled exception — crashes silently or kills scope
viewModelScope.launch {
    val data = repository.fetch()  // exception propagates and kills scope
    _state.value = State.Success(data)
}

// ✅ try/catch with typed error handling
viewModelScope.launch {
    _state.value = State.Loading
    try {
        val data = repository.fetch()
        _state.value = State.Success(data)
    } catch (e: NetworkException) {
        _state.value = State.Error(e.message, retryable = true)
    } catch (e: CancellationException) {
        throw e  // always rethrow CancellationException
    }
}

// ✅ Or use Result<T> with fold
viewModelScope.launch {
    repository.fetch()
        .onSuccess { _state.value = State.Success(it) }
        .onFailure { _state.value = State.Error(it.message) }
}
```

---

## Flow Operators

```kotlin
// ❌ Collecting inside collect — creates nested flows
viewModelScope.launch {
    userFlow.collect { user ->
        orderFlow(user.id).collect { orders ->  // nested collect — anti-pattern
            _state.value = State.Success(user, orders)
        }
    }
}

// ✅ combine / flatMapLatest
combine(userFlow, orderFlow) { user, orders ->
    State.Success(user, orders)
}.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), State.Loading)

// ✅ flatMapLatest — cancels previous when new value arrives
userFlow.flatMapLatest { user ->
    orderFlow(user.id)
}.collect { orders -> ... }
```

---

## callbackFlow

```kotlin
// ❌ Callback flow with leak — no awaitClose
fun locationUpdates(): Flow<Location> = callbackFlow {
    val listener = LocationListener { trySend(it) }
    locationManager.requestUpdates(listener)
    // Missing awaitClose — listener never removed, memory leak
}

// ✅ Always use awaitClose
fun locationUpdates(): Flow<Location> = callbackFlow {
    val listener = LocationListener { trySend(it) }
    locationManager.requestUpdates(listener)
    awaitClose {
        locationManager.removeUpdates(listener)
    }
}
```

---

## stateIn Best Practices

```kotlin
// ❌ Eagerly started — keeps collecting even when UI is in background
val state = repository.flow.stateIn(viewModelScope, SharingStarted.Eagerly, Initial)

// ✅ WhileSubscribed(5000) — stops 5s after last subscriber (survives config change)
val state = repository.flow
    .map { it.toUiState() }
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = UiState.Loading
    )
```
