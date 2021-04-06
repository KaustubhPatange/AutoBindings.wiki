## Table of contents

- [Setup](#setup)
- [Configurations](#configurations)

### Setup

**Autobindings** provides some set of compiler options that can be changed through gradle build scripts.

```groovy
android {
    ...
    defaultConfig {
        ...
        javaCompileOptions {
            annotationProcessorOptions {
                arguments += [
                    "autobindings.incremental":"false",
                    ...
                ]
            }
        }
    }
}
```

### Configurations

| Option | Information | Default | Added in |
| ------ | ----------- | ------- | -------- |
| `autobindings.incremental` | Instructs the compiler to support incremental annotation processing. | `true` | `1.1-beta03` |
