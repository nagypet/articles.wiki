Why? Well, serialization works, but it has some drawbacks. The reader must use the very same version of the class having been serialized then the writer. With other words, handling of different versions is a nightmare, and mostly cannot be solved. If someone puts a stream of serialized objects into a message queue, he or she must ensure, that the whole queue is processed before a version upgrade. It is enough to insert a new property into the class, and previously serialized objects cannot be deserialized any more.

So we make a Json conversion instead, because Json is flexible enough. We can instruct the ObjectMapper not to stop at an unknown property, so we can easily deserialize an object written with a newer version of the same class.

```Java
private static ObjectMapper createMapper(MapperType type)
{
    ObjectMapper mapper = MapperType.JSON.equals(type) ? new ObjectMapper() : new ObjectMapper(new YAMLFactory());
    mapper.configure(SerializationFeature.FAIL_ON_EMPTY_BEANS, false);
    mapper.configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    // We encode timestamps with millisecond precision
    mapper.setDateFormat(new SimpleDateFormat(Constants.DEFAULT_JACKSON_TIMESTAMPFORMAT));
    SimpleModule module = new SimpleModule();
    module.addSerializer(new CustomLocalDateSerializer());
    module.addSerializer(new CustomLocalDateTimeSerializer());
    module.addDeserializer(Date.class, new CustomDateDeserializer());
    module.addDeserializer(LocalDate.class, new CustomLocalDateDeserializer());
    module.addDeserializer(LocalDateTime.class, new CustomLocalDateTimeDeserializer());
    mapper.registerModule(module);

    return mapper;
}
```

I have developed a good Json converter, which can be used like this:


```Java
@AllArgsConstructor
@ToString
@EqualsAndHashCode
@Getter
static class Example implements JsonSerializable
{
    private final String name;
    private final int age;
    private final Date date;
    private final LocalDate localDate;
    private final LocalDateTime localDateTime;

    public Example()
    {
        this.name = null;
        age = 0;
        date = null;
        localDate = null;
        localDateTime = null;
    }

    @Override
    public void finalizeJsonDeserialization()
    {
        log.debug("finalizeJsonDeserialization() called!");
    }
}

@Test
void toJsonRoundtrip() throws IOException
{
    Calendar cal = Calendar.getInstance();
    cal.set(2020, 4, 1, 10, 0, 0);
    cal.set(Calendar.MILLISECOND, 100);
    Example originalObject = new Example("Nagy", 55,
            cal.getTime(),
            LocalDate.of(2020,5,11),
            LocalDateTime.of(2020,5,11, 10, 10, 10));

    String jsonString = originalObject.toJson();
    log.debug(jsonString);
    Example decodedObject = JsonSerializable.fromJson(jsonString, Example.class);
    log.debug("original: " + originalObject.toString());
    log.debug("decoded:  " + decodedObject.toString());
    Assertions.assertEquals(originalObject, decodedObject);
}
```
 

```
2021-04-04 10:23:17.370 DEBUG --- [main           ] JsonSerializableTest            82 : {"name":"Nagy","age":55,"date":"2020-05-01 10:00:00.100","localDate":"2020-05-11","localDateTime":"2020-05-11 10:10:10.000"} 
2021-04-04 10:23:17.410 DEBUG --- [main           ] JsonSerializableTest            66 : finalizeJsonDeserialization() called! 
2021-04-04 10:23:17.422 DEBUG --- [main           ] JsonSerializableTest            84 : original: JsonSerializableTest.Example(name=Nagy, age=55, date=Fri May 01 10:00:00 CEST 2020, localDate=2020-05-11, localDateTime=2020-05-11T10:10:10) 
2021-04-04 10:23:17.422 DEBUG --- [main           ] JsonSerializableTest            85 : decoded:  JsonSerializableTest.Example(name=Nagy, age=55, date=Fri May 01 10:00:00 CEST 2020, localDate=2020-05-11, localDateTime=2020-05-11T10:10:10) 
```

[Sources in GitHub](https://github.com/nagypet/spvitamin/tree/master/spvitamin-spring-general/src/main/java/hu/perit/spvitamin/spring/json)