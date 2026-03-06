# Android Design Issues Catalogue

## God ViewModel

**Signal:** ViewModel > 300 lines, handles UI formatting, navigation, caching, analytics, AND business logic.

```kotlin
// ❌ God ViewModel
class DashboardViewModel(private val context: Context) : ViewModel() {
    // network
    fun fetchData() { /* calls 4 repos directly */ }
    // formatting
    fun formatDate(ts: Long) = SimpleDateFormat("dd/MM", Locale.getDefault()).format(ts)
    // navigation
    fun onItemClick(id: String) { NavController.navigate("detail/$id") }
    // analytics
    fun trackView() { Firebase.analytics.logEvent("dashboard_viewed", null) }
    // caching
    val cache = HashMap<String, Any>()
}

// ✅ Decomposed
class DashboardViewModel(
    private val getDashboardUseCase: GetDashboardUseCase,  // business logic
    private val analyticsHandler: AnalyticsHandler,         // analytics
    private val navigator: DashboardNavigator               // navigation
) : ViewModel()
// date formatting → DateFormatter utility / UseCase
// caching → CacheHandler or repository concern
```

---

## Anemic Domain Model

**Signal:** Domain objects are pure data holders; all logic lives in ViewModels or Repositories.

```kotlin
// ❌ Anemic — domain object has no behavior
data class Order(val items: List<OrderItem>, val status: String, val total: Double)

// All logic scattered in ViewModel:
fun isOrderCancellable(order: Order) = order.status == "PENDING" && order.total < 1000

// ✅ Rich domain model
data class Order(val items: List<OrderItem>, val status: OrderStatus, val total: Double) {
    fun isCancellable() = status == OrderStatus.PENDING && total < 1000
    fun totalWithTax(rate: Double) = total * (1 + rate)
}
```

---

## Leaky Repository Abstraction

**Signal:** Repository returns Room `@Entity` or Retrofit DTO directly to domain/UI layer.

```kotlin
// ❌ Data layer leaks into domain
@Entity(tableName = "users")
data class UserEntity(
    @PrimaryKey val id: String,
    @ColumnInfo(name = "first_name") val firstName: String
)
// Repository returns UserEntity directly to ViewModel ← BAD

// ✅ Mapping at the boundary
data class User(val id: String, val firstName: String)  // domain model, no Room annotations

class UserRepositoryImpl : UserRepository {
    override suspend fun getUser(id: String): User =
        userDao.get(id).toDomain()  // map at data layer boundary
}
fun UserEntity.toDomain() = User(id = id, firstName = firstName)
```

---

## Broken MVI Contract

**Signal:** Intent is not sealed, State is not immutable, Effect is replayable.

```kotlin
// ❌ Broken MVI
class ProductViewModel : ViewModel() {
    var state = MutableLiveData<Any>()          // not typed
    fun doSomething(action: String) { ... }     // stringly-typed intent
    val errorEvent = MutableLiveData<String>()  // replayable effect ← bad
}

// ✅ Proper MVI contract
sealed interface ProductIntent {
    data class Load(val id: String) : ProductIntent
    object Retry : ProductIntent
}

data class ProductState(
    val isLoading: Boolean = false,
    val product: Product? = null,
    val error: String? = null
)

sealed interface ProductEffect {
    data class ShowSnackbar(val message: String) : ProductEffect
    data class NavigateTo(val route: String) : ProductEffect
}

class ProductViewModel : ViewModel() {
    private val _state = MutableStateFlow(ProductState())
    val state: StateFlow<ProductState> = _state.asStateFlow()

    private val _effect = Channel<ProductEffect>(Channel.BUFFERED)
    val effect = _effect.receiveAsFlow()  // one-shot, not replayable

    fun handleIntent(intent: ProductIntent) { ... }
}
```

---

## Missing UseCase Layer

**Signal:** ViewModel calls Repository directly for business operations.

```kotlin
// ❌ ViewModel does business logic
class CartViewModel(
    private val cartRepo: CartRepository,
    private val inventoryRepo: InventoryRepository
) : ViewModel() {
    fun checkout() = viewModelScope.launch {
        val items = cartRepo.getItems()
        items.forEach { item ->
            if (inventoryRepo.getStock(item.id) < item.quantity)
                throw OutOfStockException(item)
        }
        cartRepo.placeOrder(items)
    }
}

// ✅ Business logic in UseCase
class CheckoutUseCase(
    private val cartRepository: CartRepository,
    private val inventoryRepository: InventoryRepository
) {
    suspend operator fun invoke(): Result<Order> { ... }
}
class CartViewModel(private val checkoutUseCase: CheckoutUseCase) : ViewModel()
```

---

## UseCase Doing Too Much

**Signal:** Single UseCase calls 3+ repositories, has complex branching, or handles multiple business scenarios.

Split by: one primary business operation per UseCase.
```kotlin
// ❌ Too broad
class UserProfileUseCase { /* fetches, validates, updates, sends notification, logs */ }

// ✅ Focused
class GetUserProfileUseCase(...)
class UpdateUserProfileUseCase(...)
class ValidateProfileUseCase(...)
```

---

## Handler Interface Pattern (Domain Layer)

These three interfaces belong in the **Domain layer** and are injected everywhere they're needed:

```kotlin
// Domain layer — no Android imports
interface ErrorHandler {
    fun handle(throwable: Throwable, context: String = "")
    fun handleNonFatal(throwable: Throwable, context: String = "")
}

interface PerfHandler {
    fun startTrace(name: String)
    fun stopTrace(name: String)
    fun recordMetric(name: String, value: Long)
}

interface CacheHandler {
    suspend fun <T> getOrFetch(key: String, ttl: Duration, fetch: suspend () -> T): T
    suspend fun invalidate(key: String)
    suspend fun invalidateAll()
}

// Data layer — implementations with Firebase/third-party
class FirebaseErrorHandler(private val crashlytics: FirebaseCrashlytics) : ErrorHandler {
    override fun handle(t: Throwable, ctx: String) = crashlytics.recordException(t)
    override fun handleNonFatal(t: Throwable, ctx: String) = crashlytics.log("$ctx: ${t.message}")
}
```
