# ByteHide Shield for JVM

Enterprise-grade code protection for Java, Kotlin and Android applications.

Shield applies multiple layers of obfuscation and hardening transformations directly to your compiled bytecode, making reverse engineering significantly more difficult without affecting runtime performance.

## Protections

| Protection | Description |
|---|---|
| **String Encryption** | Encrypts string literals and decrypts them at runtime |
| **Control Flow Obfuscation** | Restructures method control flow with opaque predicates and flattening |
| **Name Obfuscation** | Renames classes, methods and fields to meaningless identifiers |
| **Constant Mutation** | Transforms numeric constants into computed expressions |
| **Debug Info Removal** | Strips source file names, line numbers and local variable tables |

## Installation

### Gradle Plugin

Add to your `build.gradle.kts`:

```kotlin
plugins {
    id("com.bytehide.shield") version "1.1.2"
}

shield {
    token = "your-project-token"
}
```

Or in `build.gradle` (Groovy):

```groovy
plugins {
    id 'com.bytehide.shield' version '1.1.2'
}

shield {
    token = 'your-project-token'
}
```

### Standalone CLI

```bash
curl -fsSL https://repo1.maven.org/maven2/com/bytehide/shield/shield-java-cli/1.1.2/shield-java-cli-1.1.2.jar -o shield-cli.jar
java -jar shield-cli.jar -c config.json
```

## Configuration

Shield can be configured through the Gradle DSL or a JSON configuration file:

```kotlin
shield {
    token = "your-project-token"
    
    protections {
        stringEncryption = true
        controlFlowObfuscation = true
        nameObfuscation = true
        constantMutation = true
        debugInfoRemoval = true
    }
    
    exclude(
        "com.example.models",           // exclude package from all protections
        "com.example.api:StringEncryption" // exclude from specific protection
    )
}
```

## Platform Support

- **Java** 11+
- **Kotlin** (JVM target)
- **Android** (via Gradle plugin with AGP 8.x+)
- **Gradle** 8.x / 9.x

## Documentation

Full documentation is available at [docs.bytehide.com](https://docs.bytehide.com/platforms/android/products/shield).

## License

Proprietary. See [Terms of Service](https://bytehide.com/terms).

---

Built by [ByteHide](https://bytehide.com)
