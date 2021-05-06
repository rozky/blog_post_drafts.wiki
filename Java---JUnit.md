# ParameterizedTest

```java
@ParameterizedTest
@EnumSource(mode = EnumSource.Mode.EXCLUDE,
            names = { "UPLOAD_COMPLETED", "NOTIFICATION_FAILED" },
            value = ExportEntity.ExportState.class)
```