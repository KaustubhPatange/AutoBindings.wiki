Eliminates the need for writing separate `TypeConverter` classes for custom types when using [Room](https://developer.android.com/topic/libraries/architecture/room).

> Supports serialization with [Gson](https://github.com/google/gson), [Moshi](https://github.com/square/moshi), [kotlinx-serialization](https://github.com/Kotlin/kotlinx.serialization).

### Examples

- Standard data classes (POJO). The following annotation will create a `UserConverter` class which can then be added to `TypeConverters` in Database.

```kotlin
// Serialize with Gson
@AutoGenerateConverter(using = ConverterType.GSON)
@Entity(...) data class User(val name: String, val age: Int)

// Serialize with Moshi
@AutoGenerateConverter(using = ConverterType.MOSHI)
@Entity(...) data class User(val name: String, val age: Int)

// Serialize with Kotlinx serialization
@Serializable
@AutoGenerateConverter(using = ConverterType.KOTLIN_SERIALIZATION)
@Entity(...) data class User(val name: String, val age: Int)
```

- Support for `List<T>` types.

```kotlin
// Serialize with Gson
@AutoGenerateListConverter(using = ConverterType.GSON) // Creates a HobbyListConverter class
data class Hobby(val name: String, ...)

@AutoGenerateConverter(using = ConverterType.GSON) // Creates a UserConverter class
@Entity(...) data class User(val name: String, val age: Int, val hobbies: List<Hobby>) 
```

### Adding to `TypeConverters`

- Make sure to include the package name when adding them to `TypeConverters`. By default, it has the same package name as of an `entity`. This is most likely a compiler problem but should be fixed in future `Kotlin` releases.

```kotlin
@TypeConverters(
    com.package.name.HobbyListConverter::class,
    com.package.name.UserConverter::class
)
abstract class MyDatabase : RoomDatabase() {
    ...
}
```

### Built-in support for `Enums`

If your entity contains an enum field the library will automatically generate the required `TypeConverter` for that element. You can override this behavior by annotating the enum field with `@IgnoreConverter` which will explicitly tells the processor not to generate those.

### Resource

- [Medium article](https://medium.com/@developerkp16/auto-generate-typeconverters-for-entity-classes-room-1b40a793c146)