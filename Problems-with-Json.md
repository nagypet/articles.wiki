While Json is a super thing, there are a few details to pay attention to.

* Hassle with date type fields: an agreement must be made between the client and the server as to the format in which the date type field is encoded. I think the best is the millisecond resolution, human-readable, localtime format. In my Json encoder/decoder implementation I created special `JsonDesrializer` classes for `Date`, `LocalDate` and `LocalDateTime`, in order they are able to deserialize date fields from the vast majority of known string type representations of date values.

```
public class CustomDateDeserializer extends JsonDeserializer<Date>
{

    @Override
    public Date deserialize(JsonParser jp, DeserializationContext ctxt) throws IOException
    {

        if (StringUtils.isBlank(jp.getText()))
        {
            return null;
        }

        try
        {
            return DateUtils.parseDate(jp.getText(), AcceptedDateFormats.getAcceptedDateFormats().toArray(new String[0]));
        }
        catch (ParseException e)
        {
            throw new InvalidFormatException(jp, e.getMessage(), jp.getText(), Date.class);
        }
    }


    @Override
    public Class<Date> handledType()
    {
        return Date.class;
    }
}

@NoArgsConstructor(access = AccessLevel.PRIVATE)
@Getter
public final class AcceptedDateFormats
{
    private static final List<String> FORMATS = new ArrayList<>();

    static
    {
        FORMATS.add("yyyy-MM-dd HH:mm:ss.SSS");
        FORMATS.add("yyyy-MM-dd HH:mm:ss");
        FORMATS.add("yyyy-MM-dd HH:mm");
        FORMATS.add("yyyy-MM-dd");
        FORMATS.add("yyyy-MM-dd'T'HH:mm:ss.SSS");
        FORMATS.add("yyyy-MM-dd'T'HH:mm:ss");
        FORMATS.add("yyyy-MM-dd'T'HH:mm");
        FORMATS.add("yyyy-MM-dd'T'HH:mm:ss.SSSZ");
        FORMATS.add("yyyy-MM-dd'T'HH:mm:ss.SSSXXX");
    }

    public static List<String> getAcceptedDateFormats()
    {
        return Collections.unmodifiableList(FORMATS);
    }
}
```

See the implementation in [spvitamin](https://github.com/nagypet/spvitamin/blob/master/spvitamin-spring-general/src/main/java/hu/perit/spvitamin/spring/json/CustomDateDeserializer.java)