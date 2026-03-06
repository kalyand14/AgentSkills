# Android Security — Best Practices Reference

## No Hardcoded Secrets

```kotlin
// ❌ Hardcoded API key — visible in APK decompilation
class ApiClient {
    private val apiKey = "sk-abc123xyz"
    private val baseUrl = "http://api.example.com"  // http also bad
}

// ✅ From BuildConfig (injected at build time via secrets.properties)
class ApiClient {
    private val apiKey = BuildConfig.API_KEY
    private val baseUrl = BuildConfig.BASE_URL  // https
}

// secrets.properties (gitignored):
// API_KEY=sk-abc123xyz

// build.gradle.kts:
// buildConfigField("String", "API_KEY", "\"${properties["API_KEY"]}\"")
```

---

## No PII in Logs

```kotlin
// ❌ Logging sensitive data
Log.d("Auth", "Login success for user: ${user.email}, token: ${response.token}")
Log.e("Payment", "Card error for: ${card.number}")

// ✅ Log IDs only, never values
Log.d("Auth", "Login success for userId: ${user.id}")
Log.e("Payment", "Card error for cardId: ${card.id}")

// ✅ Strip logs in release builds via ProGuard
// -assumenosideeffects class android.util.Log { *; }
```

---

## Encrypted Storage

```kotlin
// ❌ Plain SharedPreferences for sensitive data
prefs.edit().putString("auth_token", token).apply()

// ✅ EncryptedSharedPreferences
val masterKey = MasterKey.Builder(context)
    .setKeyScheme(MasterKey.KeyScheme.AES256_GCM)
    .build()

val encryptedPrefs = EncryptedSharedPreferences.create(
    context,
    "secure_prefs",
    masterKey,
    EncryptedSharedPreferences.PrefKeyEncryptionScheme.AES256_SIV,
    EncryptedSharedPreferences.PrefValueEncryptionScheme.AES256_GCM
)
encryptedPrefs.edit().putString("auth_token", token).apply()
```

---

## AndroidManifest — Exported Components

```xml
<!-- ❌ Implicitly exported — accessible to other apps -->
<activity android:name=".DeepLinkActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
    </intent-filter>
</activity>

<!-- ✅ Explicitly declared + permission protected if needed -->
<activity
    android:name=".DeepLinkActivity"
    android:exported="true"
    android:permission="com.example.DEEP_LINK_PERMISSION">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:scheme="https" android:host="example.com" />
    </intent-filter>
</activity>
```

---

## Input Validation

```kotlin
// ❌ No validation — path traversal possible
fun loadFile(fileName: String): File {
    return File(filesDir, fileName)  // fileName = "../../etc/passwd"
}

// ✅ Validate and sanitise
fun loadFile(fileName: String): File {
    require(fileName.matches(Regex("[a-zA-Z0-9_\\-.]+"))) {
        "Invalid file name: $fileName"
    }
    val file = File(filesDir, fileName)
    require(file.canonicalPath.startsWith(filesDir.canonicalPath)) {
        "Path traversal detected"
    }
    return file
}
```

---

## Network Security

```kotlin
// ❌ Allowing cleartext (http://)
// AndroidManifest: android:usesCleartextTraffic="true"  ← never in production

// ✅ Network Security Config — explicit per-domain rules
// res/xml/network_security_config.xml
```
```xml
<network-security-config>
    <base-config cleartextTrafficPermitted="false">
        <trust-anchors>
            <certificates src="system" />
        </trust-anchors>
    </base-config>
    <!-- Only allow cleartext for local debug -->
    <debug-overrides>
        <trust-anchors>
            <certificates src="user" />
        </trust-anchors>
    </debug-overrides>
</network-security-config>
```

---

## ProGuard Rules for Sensitive Classes

```proguard
# Keep data models used in serialization
-keep class com.example.data.model.** { *; }

# Remove all logging in release
-assumenosideeffects class android.util.Log {
    public static int d(...);
    public static int v(...);
    public static int i(...);
}

# Obfuscate everything else
-repackageclasses ''
-allowaccessmodification
```
