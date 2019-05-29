## Conditionally exclude subproject from the main build

In `settings.gradle` add the following condition:
```gradle
rootProject.name = 'my-project'

include 'my-project-service'

if (hasProperty("runIntegrationTest")) {
    include 'my-project-integration-test'
}
```

Then you need to add `-PrunIntegrationTest` to CLI command if you want to include `my-project-integration-test` sub-project otherwise it will be excluded(default behaviour). 

   * `./gradlew -PrunIntegrationTest build` builds both `my-project-service` and `my-project-integration-test`  
   * `./gradlew build` builds only `my-project-service`.

## Make system properties pass via in CLI available in Test tasks

Add the following to `build.gradle`:

```gradle
test {
    systemProperties(System.getProperties())
}
```

Usage: `./gradlew clean build -Dmy.property=xyz`