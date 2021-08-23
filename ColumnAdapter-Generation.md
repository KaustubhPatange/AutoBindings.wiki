_API might be unstable if you find any issues feel free to report them._

Eliminates the need for writing a custom `ColumnAdapter` for [SQLDelight](https://github.com/cashapp/sqldelight), check [sample-ktx](https://github.com/KaustubhPatange/AutoBindings/tree/master/sample-ktx) app to see a running sample.

> Supports serialization with [Gson](https://github.com/google/gson), [Moshi](https://github.com/square/moshi), [kotlinx-serialization](https://github.com/Kotlin/kotlinx.serialization).

### Setup

```groovy
implementation 'io.github.kaustubhpatange:autobindings-sqldelight:<version>'

// Kotlin
apply plugin: 'kotlin-kapt' // at top of your module build.gradle file
kapt 'io.github.kaustubhpatange:autobindings-compiler:<version>'
// Java
annotationProcessor 'io.github.kaustubhpatange:autobindings-compiler:<version>'
```

### Example

- Each column adapter is backed (enclosed) by an `interface`. So you can declare multiple adapters in the same `interface` which will generate a `Impl` class ready for use.

```kotlin
@JsonClass(generateAdapter = true) // Required for Moshi
data class User(val name: String, val age: Int)

// Serialize with Moshi. Make sure to add the dependency
@AutoGenerateSQLDelightAdapters(using = ConverterType.MOSHI)
interface SQLDelightAdapters {
    fun dataConverter(): ColumnAdapter<User, String>
    // Support for List<T>
    fun dataListConverter(): ColumnAdapter<List<User>, String>
    // Support for Map<K, V>, Pair<K, V>, Dictionary<K, V>
    fun dataMapConverter(): ColumnAdapter<Map<String, User>, String>
}
```

- You must always ensure that the second argument for `ColumnAdapter` must be `String` so they can be mapped to a `TEXT` data otherwise processor will throw an exception.
- The resulting class will implement the `interface` & will generate all the necessary code.
- The `Impl` class can then be used as shown below. You can also inject this `interface` with a dependency injection framework and use it (similar to [retrofit](https://github.com/square/retrofit)).

```kotlin
// usage
val database = Database(driver, DataDomainAdapter = DataDomain.Adapter(
    dataListAdapter = SQLDelightAdaptersImpl.dataListConverter
))
```
