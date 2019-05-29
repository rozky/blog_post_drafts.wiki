## Conditionally include subproject in the main build

TBD

## Make system properties pass via in CLI available in Test tasks

Add the following to `build.gradle`:

```gradle
test {
    systemProperties(System.getProperties())
}
```

Usage: `./gradlew clean build -Dmy.property=xyz`