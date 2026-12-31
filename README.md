# Pentabit Billing

Maven repository for the Pentabit Billing SDK (in-app purchases and subscriptions for Google Play and the Amazon Appstore). This repository holds released binaries only.

Latest version: **1.2.1**

## Use it

`settings.gradle.kts`:

```kotlin
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven("https://pentabit-labs-llc.github.io/pentabit-billing/maven-repo") {
            content { includeGroup("com.pentabit.billing") }
        }
    }
}
```

`app/build.gradle.kts`:

```kotlin
dependencies {
    implementation("com.pentabit.billing:pentabit-billing:1.2.1")
}
```

Play Billing 8.0.0 and kotlinx-coroutines-android come in with it. The Amazon Appstore SDK is inside the AAR, so do not add it yourself.
