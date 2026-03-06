# Code Quality — Nullable Design, Method Contracts & Recursive Responsibility

## Nullable Design

### The Nullable Overload Problem

When a data class accumulates nullable fields, it usually signals that multiple
distinct domain states have been collapsed into one class.

```kotlin
// ❌ Nullable overload — what does this actually represent?
data class UserProfile(
    val id: String,
    val name: String,
    val email: String?,          // registered but unverified?
    val avatarUrl: String?,      // no photo uploaded?
    val premiumSince: Date?,     // free tier?
    val deletedAt: Date?,        // soft-deleted?
    val externalId: String?,     // linked social account?
    val invitedBy: String?       // invited user?
)
// 5 nullable fields = at least 32 possible states. Most are invalid combinations.

// ✅ Sealed hierarchy — each state is explicit and valid
sealed interface UserProfile {
    val id: String
    val name: String

    data class Unverified(
        override val id: String,
        override val name: String,
        val email: String
    ) : UserProfile

    data class Active(
        override val id: String,
        override val name: String,
        val email: String,
        val avatarUrl: String?,       // genuinely optional
        val tier: UserTier
    ) : UserProfile

    data class Deleted(
        override val id: String,
        override val name: String,
        val deletedAt: Date
    ) : UserProfile
}

enum class UserTier { Free, Premium }
```

---

### Nullable as Error Signal — Use Result Instead

```kotlin
// ❌ Nullable return used to signal failure
suspend fun fetchOrder(id: String): Order? {
    return try { api.getOrder(id) } catch (e: Exception) { null }
}
// Caller can't tell: does null mean "not found", "network error", or "unauthorised"?

// ✅ Result<T> — failure carries information
suspend fun fetchOrder(id: String): Result<Order> {
    return runCatching { api.getOrder(id) }
}
// Caller:
fetchOrder(id)
    .onSuccess { showOrder(it) }
    .onFailure { handleError(it) }
```

---

### Default Values over Nullable

```kotlin
// ❌ Nullable where a default makes sense
data class PaginationConfig(
    val pageSize: Int?,
    val offset: Int?,
    val sortBy: String?
)

// ✅ Defaults — no caller needs to handle nulls
data class PaginationConfig(
    val pageSize: Int = 20,
    val offset: Int = 0,
    val sortBy: String = "created_at"
)
```

---

## Method Contract Quality

### The Nullable Param + Branching Problem

```kotlin
// ❌ One function doing multiple jobs via nullable flags
fun syncUser(
    userId: String,
    forceRefresh: Boolean?,    // null = use cache
    targetAccount: String?,    // null = primary account
    notifyOnComplete: Boolean?,// null = no notification
    fallbackData: UserData?    // null = no fallback
) {
    if (forceRefresh == true) {
        // fetch remote...
    } else if (fallbackData != null) {
        // use fallback...
    }
    val account = targetAccount ?: "primary"
    if (notifyOnComplete == true) {
        // notify...
    }
    // This function has 4 different execution paths and does 3 different things
}

// ✅ Decomposed into focused functions with clear contracts
fun syncUser(userId: String, account: String = "primary") { ... }
fun syncUserForced(userId: String) { ... }
fun syncUserWithFallback(userId: String, fallback: UserData) { ... }

// Or use a config object when grouping is genuinely needed
data class SyncConfig(
    val forceRefresh: Boolean = false,
    val account: String = "primary"
)
fun syncUser(userId: String, config: SyncConfig = SyncConfig()) { ... }
// Notification is a side effect — inject NotificationHandler instead
```

---

### Boolean Parameter Flags

```kotlin
// ❌ Boolean flag inverts meaning — confusing to call
fun formatDate(date: Date, useIso: Boolean): String { ... }
// formatDate(date, true)  ← what does true mean at the call site?
// formatDate(date, false) ← false?

// ✅ Two clearly named functions
fun formatDateIso(date: Date): String { ... }
fun formatDateDisplay(date: Date): String { ... }
```

---

### Guard Clauses over Deep Nesting

```kotlin
// ❌ Arrow code — 4 levels deep
fun processPayment(order: Order?) {
    if (order != null) {
        if (order.items.isNotEmpty()) {
            if (order.total > 0) {
                if (paymentGateway.isAvailable()) {
                    // actual logic here, buried
                    paymentGateway.charge(order.total)
                }
            }
        }
    }
}

// ✅ Guard clauses — happy path is un-nested
fun processPayment(order: Order?) {
    requireNotNull(order) { "Order must not be null" }
    require(order.items.isNotEmpty()) { "Order must have items" }
    require(order.total > 0) { "Order total must be positive" }
    check(paymentGateway.isAvailable()) { "Payment gateway unavailable" }

    paymentGateway.charge(order.total)  // clear, readable, un-nested
}
```

---

## Recursive Responsibility

### One Job Per Recursive Function

```kotlin
// ❌ Recursive function doing multiple things:
//    1. Traversing the tree
//    2. Filtering nodes
//    3. Writing to database
//    4. Logging
fun processNode(node: TreeNode, depth: Int = 0): List<Result> {
    val results = mutableListOf<Result>()
    if (node.isValid()) {
        Log.d("Tree", "Processing ${node.id} at depth $depth")  // logging
        db.save(node.toEntity())                                  // persistence
        results.add(node.toResult())                              // transform
    }
    node.children.forEach {                                       // recursion
        results.addAll(processNode(it, depth + 1))
    }
    return results
}

// ✅ Each concern separated — recursion only traverses
fun traverseTree(node: TreeNode): Sequence<TreeNode> = sequence {
    yield(node)
    node.children.forEach { yieldAll(traverseTree(it)) }
}

// Callers compose behaviour:
val validNodes = traverseTree(root).filter { it.isValid() }
val results = validNodes.map { it.toResult() }.toList()
validNodes.forEach { db.save(it.toEntity()) }
validNodes.forEach { Log.d("Tree", "Processed ${it.id}") }
```

---

### tailrec for Stack Safety

```kotlin
// ❌ Deep recursion without tailrec — StackOverflowError on large inputs
fun factorial(n: Long): Long =
    if (n <= 1) 1 else n * factorial(n - 1)
// Not tail-recursive — compiler can't optimise

// ✅ tailrec — compiler converts to a loop
tailrec fun factorial(n: Long, acc: Long = 1): Long =
    if (n <= 1) acc else factorial(n - 1, n * acc)

// For tree traversal — prefer iterative with explicit stack for unbounded depth
fun traverseIterative(root: TreeNode): List<TreeNode> {
    val result = mutableListOf<TreeNode>()
    val stack = ArrayDeque<TreeNode>()
    stack.addLast(root)
    while (stack.isNotEmpty()) {
        val node = stack.removeLast()
        result.add(node)
        node.children.reversed().forEach { stack.addLast(it) }
    }
    return result
}
```

---

### Explicit Base Case

```kotlin
// ❌ Missing base case — infinite recursion
fun findRoot(node: TreeNode): TreeNode =
    findRoot(node.parent)  // what if parent is null?

// ✅ Explicit base case first
fun findRoot(node: TreeNode): TreeNode =
    if (node.parent == null) node else findRoot(node.parent)

// Even better — document the invariant
/**
 * Returns the root of the tree.
 * @param node any node in the tree (must be part of a finite acyclic tree)
 */
tailrec fun findRoot(node: TreeNode): TreeNode =
    if (node.parent == null) node else findRoot(node.parent)
```
