This task seems simple, but there are a few pitfalls. First of all there are a lot of time formats such as Date, Timestamp, LocalDate, LocalDateTime, OffsetDateTime, ZonedDateTime, Instant, etc. When sending time data throgh a network we have to consider a lot of different aspects.

Most probably we will use Json to transfer time values. I personally prefer to serialize time data in a human readable form, e.g.: `2023-11-26T22:36:10+0100`. To achieve this, the most appropriate type is the `OffsetDateTime`, because this has two parts: a simple timestamp, which is local time, and an offset of the time zone. The offset is +0200 in Europe in the summer, and +0100 in winter. This is very good, because you can easily read the time in your most comfortable local time, though it is a precise point in time, independently of your current location. I recommend to use OffsetDateTime in the database and in REST interfaces as well. 

I see many software systems, where developers are using simply LocalDateTime. This is of course a bad idea, because of two reasons:
- The software will only be usable in your time zone
- There may be some negative side effects when standard time is changed to DST (daylight saving time) and back. Especially at the end of october as we turn back the clock by one hour.

All right, so we will use OffsetDateTime in our service, but others may consume our service using weird programming languages, and we cannot control, how they serialize their timestamps.

Generally speaking I am a fan of being precise, when developing software, but in the case of deserializing a timestamp from Json I am rather a bit lenient. My approach is to not throwing exceptions but trying to convert everything to the target timestamp format.

How to do that? The most common way to serialize/deserialize Java types into Json, is the use of `ObjectMapper` from the `com.fasterxml.jackson.core:jackson-core` package. This does not support the new timestamp types, such as ZonedDateTime and the others, only if we register an additional module. For that we have to include the dependency `com.fasterxml.jackson.datatype:jackson-datatype-jsr310` and register the module as follows:

```java
private static ObjectMapper getObjectMapperWithJavaTimeModul()
{
    ObjectMapper mapper = new ObjectMapper();
    mapper.registerModule(new JavaTimeModule());
    return mapper;
}
```

That is fine, but there is a better one:
```java
private static ObjectMapper getObjectMapperWithSpvitaminTimeModul()
{
    return SpvitaminObjectMapper.createMapper(SpvitaminObjectMapper.MapperType.JSON);
}
```

To show the difference I have written a small unit test, which converts some time formats into different types.
```java
@Test
void testDeserialization() throws JsonProcessingException
{
    testDeserialization("2023-11-26 09:53");
    testDeserialization("2023-11-26 09:53:10.123");
    testDeserialization("2023-11-26 23:53:10.123-0200");
    testDeserialization("2023-11-26T09:53");
    testDeserialization("2023-11-26T09:53:10.123");
    testDeserialization("2023-11-26T09:53:10.123+0200");
    testDeserialization("2023-11-26T09:53:10.123+0400");
}
```

```

```