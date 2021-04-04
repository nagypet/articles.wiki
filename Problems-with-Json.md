While Json is a super thing, there are a few details to pay attention to.

* Hassle with date type fields: an agreement must be made between the client and the server as to the format in which the date type field is encoded. I think the best is the millisecond resolution, human-readable, localtime format. In my Json encoder/decoder implementation I created special `JsonDesrializer` classes for `Date`, `LocalDate` and `LocalDateTime`, in order they are able to deserialize date fields from the vast majority of known string type representations of date values.

```
public class CustomDateDeserializer extends JsonDeserializer<Date> {

    @Override
    public Date deserialize(JsonParser jp, DeserializationContext ctxt) throws IOException {
        try {
            return DateUtils.parseDate(jp.getText(),
                    "yyyy-MM-dd HH:mm:ss.SSS",
                    "yyyy-MM-dd HH:mm:ss",
                    "yyyy-MM-dd HH:mm",
                    "yyyy-MM-dd",
                    // 2020-05-12T09:59:09.276+0000
                    "yyyy-MM-dd'T'HH:mm:ss.SSSZ");
        }
        catch (ParseException e) {
            throw new InvalidFormatException(jp, e.getMessage(), jp.getText(), Date.class);
        }
    }

    @Override
    public Class<Date> handledType() {
        return Date.class;
    }
}
```

* JSON encoding objects that can store anything in an Object type field and have an extra field that stores the data type. Currently known JSON libraries do not allow for "post-processing" after decoding. Of course it is always possible to write a custom deserializer for this type, but it’s a bit of an effort. I have chosen another solution. If your class implements the `JsonSerializable` interface, you can override the `finalizeJsonDeserialization()` method to have some special data transformation after the normal Json deserialization took place.

```
public interface JsonSerializable
{
    ...
    
	default void finalizeJsonDeserialization()
	{
		// Override if you want to some post processing. E.g. if you have a member
		// containing a data type information
		// you may want to case the data member to have the real data type.
	}
}
```