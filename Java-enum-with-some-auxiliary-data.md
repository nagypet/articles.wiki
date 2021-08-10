Very often you need an enum that also contains some extra data like e.g. an integer or string. For example, we load strings from a config file, but we want to use them as enum in our program. In this case, we can use the following pattern.

```java
@Getter
public enum Action {
    CONVERT("convert"),
    UPLOAD("upload"),
    ALL("all");

    private final String text;
    private static HashMap<String, Action> mappings;

    private static HashMap<String, Action> getMappings() {
        if (mappings == null) {
            synchronized (Action.class) {
                if (mappings == null) {
                    mappings = new HashMap<>();
                }
            }
        }

        return mappings;
    }

    Action(String text) {
        this.text = text;
        getMappings().put(text, this);
    }

    public static Action fromText(String text) {
        if (getMappings().containsKey(text)) {
            return getMappings().get(text);
        }

        throw new RuntimeException(String.format("Invalid value for enum Action '%s'!", text));
    }
}
```

However some people say, that the double checked locking pattern is not appropriate any more, but I like it. ;-)