# SOLID Violations — Android Catalogue

## S — Single Responsibility Principle

### God ViewModel
**Signal:** ViewModel has network calls, analytics, UI formatting, AND navigation logic.
```kotlin
// ❌ Bad
class ProductViewModel(private val context: Context) : ViewModel() {
    fun loadProduct(id: String) {
        // direct Retrofit call
        // writes to SharedPreferences
        // formats currency string
        // fires Firebase event
        // navigates to detail screen
    }
}

// ✅ Good — each concern extracted
class ProductViewModel(
    private val getProductUseCase: GetProductUseCase,
    private val analyticsHandler: AnalyticsHandler,
    private val navigator: Navigator
) : ViewModel() { ... }
```

### Repository Doing Too Much
**Signal:** Repository handles caching logic, network retry, data transformation, AND persistence.
```kotlin
// ❌ Bad
class UserRepository(private val api: ApiService, private val db: AppDatabase) {
    suspend fun getUser(id: String): User {
        val cached = db.userDao().get(id)
        if (cached != null && !isStale(cached)) return cached.toDomain()
        val remote = api.getUser(id)  // retry logic here too
        db.userDao().insert(remote.toEntity())
        analytics.track("user_fetched") // analytics leak
        return remote.toDomain()
    }
}
```
Extract: `CacheHandler`, separate `UserLocalDataSource`, `UserRemoteDataSource`.

---

## O — Open/Closed Principle

### Type-Switch Anti-Pattern
**Signal:** `when (type)` blocks that need editing every time a new type is added.
```kotlin
// ❌ Bad
fun render(item: FeedItem) = when (item.type) {
    "text" -> renderText(item)
    "image" -> renderImage(item)
    "video" -> renderVideo(item)
    // add new type → edit this function
}

// ✅ Good
sealed class FeedItem {
    abstract fun render(container: ViewGroup)
    data class Text(...) : FeedItem() { override fun render(...) { ... } }
    data class Image(...) : FeedItem() { override fun render(...) { ... } }
}
```

### Hardcoded Strategy
**Signal:** Business rule changes require editing existing class.
```kotlin
// ❌ Bad
class PricingEngine {
    fun calculate(user: User): Double {
        return if (user.isPremium) price * 0.8 else price
    }
}

// ✅ Good
interface PricingStrategy { fun calculate(basePrice: Double): Double }
class PremiumPricing : PricingStrategy { override fun calculate(p: Double) = p * 0.8 }
class StandardPricing : PricingStrategy { override fun calculate(p: Double) = p }
```

---

## L — Liskov Substitution Principle

### Subclass Restricts Parent Contract
```kotlin
// ❌ Bad
open class ReadWriteRepository {
    open fun save(item: Item) { ... }
}
class ReadOnlyRepository : ReadWriteRepository() {
    override fun save(item: Item) { throw UnsupportedOperationException() }
}
```
Fix: Split into `ReadRepository` and `WriteRepository` interfaces.

---

## I — Interface Segregation Principle

### Fat Repository Interface
```kotlin
// ❌ Bad
interface UserRepository {
    suspend fun getUser(id: String): User
    suspend fun saveUser(user: User)
    suspend fun deleteUser(id: String)
    suspend fun syncAll()           // only needed by background worker
    fun observeUserChanges(): Flow<User>  // only needed by UI layer
}

// ✅ Good
interface UserReader { suspend fun getUser(id: String): User }
interface UserWriter { suspend fun saveUser(user: User); suspend fun deleteUser(id: String) }
interface UserSync { suspend fun syncAll() }
```

---

## D — Dependency Inversion Principle

### Direct Instantiation
```kotlin
// ❌ Bad
class OrderViewModel : ViewModel() {
    private val repository = OrderRepository(RetrofitClient.api, AppDatabase.instance)
}

// ✅ Good — inject via constructor or Hilt
class OrderViewModel(
    private val repository: OrderRepository  // interface type preferred
) : ViewModel()
```

### Android SDK in Domain
```kotlin
// ❌ Bad — UseCase depends on Android
class FormatPriceUseCase(private val context: Context) {
    fun execute(price: Double) = context.getString(R.string.price_format, price)
}

// ✅ Good
class FormatPriceUseCase(private val formatter: PriceFormatter) {
    fun execute(price: Double) = formatter.format(price)
}
```
