```java
ObjectMapper mapper = new ObjectMapper();
mapper.disable(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES);
mapper.setSerializationInclusion(JsonInclude.Include.NON_NULL);
mapper.registerModule(new JavaTimeModule());
mapper.registerModule(customTypesModule());
```

```java
private Module customTypesModule() {
    SimpleModule module = new SimpleModule();
    module.addSerializer(FeedId.class, new FeedIdJsonSerializer());

    module.addDeserializer(FeedId.class, new FeedIdJsonDeserializer());
    module.addDeserializer(UserId.class, new UserIdJsonDeserializer());

    return module;
}

public static class FeedIdJsonSerializer extends JsonSerializer<FeedId> {
    @Override
    public void serialize(FeedId value,
                          JsonGenerator gen,
                          SerializerProvider serializers) throws IOException {
        gen.writeString(value.getId());
    }
}

public static class FeedIdJsonDeserializer extends JsonDeserializer<FeedId> {
    @Override
    public FeedId deserialize(JsonParser p,
                              DeserializationContext ctx) throws IOException, JsonProcessingException {
        return new FeedId(p.getText());
    }
}

public static class UserIdJsonDeserializer extends JsonDeserializer<UserId> {
    @Override
    public UserId deserialize(JsonParser p,
                              DeserializationContext ctx) throws IOException, JsonProcessingException {
        return new UserId(p.getText());
    }
}
```