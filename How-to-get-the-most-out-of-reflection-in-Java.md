One of the most useful invention of Java is the reflection package which in contrary of other programming languages allows the programmer to get the metadata of Java classes. Several great utilities rely on reflection, such as Jackson, the Spring Framework for dependency injection, Hibernate, JUnit, Mockito, etc.

I had in the [spvitamin](https://github.com/nagypet/spvitamin) framework a basic ReflectionUtils class since a while, but I always felt that someting was missing. Today I woke up and all of a sudden it came to my mind what is was. This was a new class - I named it Property - which unifies Fields and Methods in some matter. Actually it is a new implementation of the Member interface. Often we have solve tasks where we need the public properties of an object regardless if they are accessible by a public field or by a getter method. Such use cases include listing all the configuration properties of a spring service on an admin page, or smart logging of input parameters. 

For now let's see how the Property looks like.
```
@Getter
@EqualsAndHashCode
public class Property implements Member
{
    public enum Type
    {
        FIELD,
        GETTER
    }

    protected Type type;
    protected String name;
    protected Field field;
    protected Method getter;
    ...
}
```

Now let's see how we can get the list of properties of a class. 

```
@Slf4j
@NoArgsConstructor(access = AccessLevel.PRIVATE)
public class ReflectionUtils
{
    ...
    public static List<Property> propertiesOf(Class<?> clazz, Boolean includePrivate)
    {
        List<Property> properties = new ArrayList<>();

        List<Method> methods = gettersOf(clazz, false);
        List<Property> getterProperties = methods.stream()
                .filter(method -> BooleanUtils.isTrue(includePrivate) || Modifier.isPublic(method.getModifiers()))
                .map(method -> Property.fromGetter(method))
                .toList();

        Field[] fields = BooleanUtils.isTrue(includePrivate) ? clazz.getDeclaredFields() : clazz.getFields();
        List<Property> fieldProperties = Arrays.stream(fields)
                .filter(field -> isNonStatic(field) && field.getDeclaringClass().equals(clazz))
                .filter(field -> thereIsNoGetterWithName(getterProperties, field.getName()))
                .map(field -> Property.fromField(field))
                .toList();

        properties.addAll(fieldProperties);
        properties.addAll(getterProperties);
        return properties;
    }


    private static boolean thereIsNoGetterWithName(List<Property> getters, String name)
    {
        return getters.stream().noneMatch(method -> method.getName().equals(name));
    }
    ...
}
```

For getting the properties of all base classes as well, we have a small recursive function in the ReflectionUtils class.
```
    public static List<Property> allPropertiesOf(Class<?> clazz, Boolean includePrivate)
    {
        List<Property> properties = new ArrayList<>();

        if (clazz == null || clazz.equals(Object.class))
        {
            return properties;
        }

        // Adding properties of the superclass
        properties.addAll(allPropertiesOf(clazz.getSuperclass(), includePrivate));

        // Adding properties of self
        properties.addAll(propertiesOf(clazz, includePrivate));

        return properties;
    }
```

Of course the Property class has some utility methods, but more important that it has a get(Object) method as well so that we can easily get the value of the field or what the getter would return.
```
    public Object get(Object object) throws IllegalAccessException, InvocationTargetException
    {
        if (object == null)
        {
            return null;
        }
        if (type == Type.FIELD)
        {
            if (!field.canAccess(object) && !field.trySetAccessible())
            {
                throw new IllegalAccessException(MessageFormat.format("{0} is not accessible!", field.getName()));
            }

            return field.get(object);
        }
        else if (type == Type.GETTER)
        {
            if (!getter.canAccess(object) && !getter.trySetAccessible())
            {
                throw new IllegalAccessException(MessageFormat.format("{0} is not accessible!", field.getName()));
            }
            return getter.invoke(object);
        }
        throw new IllegalArgumentException();
    }
```

And this can be used as follows:
```
@Slf4j
class ReflectionUtilsTest
{
    private static class TestBaseClass
    {
        public String publicBaseProperty = "publicBaseProperty";
        private String privateBaseWithoutGetter = "privateBaseWithoutGetter";
        @Getter
        private String privateBaseWithGetter = "privateBaseWithGetter";

        @Getter(AccessLevel.PRIVATE)
        private String privateBaseGetter = "privateBaseGetter";

        private static String privateStaticBaseWithoutGetter = "privateStaticBaseWithoutGetter";
        @Getter
        private static String privateStaticBaseWithGetter = "privateStaticBaseWithGetter";
    }


    private static class TestClass extends TestBaseClass
    {
        public String publicProperty = "publicProperty";
        private String privateWithoutGetter = "privateWithoutGetter";

        @Getter
        private String privateWithGetter = "privateWithGetter";

        @Getter(AccessLevel.PRIVATE)
        private String privateGetter = "privateGetter";

        private static String privateStaticWithoutGetter = "privateStaticWithoutGetter";

        @Getter
        private static String privateStaticWithGetter = "privateStaticWithGetter";

        public String getSomething()
        {
            return "something";
        }
    }


    @Test
    void testAllPropertiesOfWithoutPrivate() throws InvocationTargetException, IllegalAccessException
    {
        List<Property> properties = ReflectionUtils.allPropertiesOf(TestClass.class, false);
        log.debug(properties.toString());
        Assertions.assertThat(properties).hasSize(5);

        TestClass testClass = new TestClass();
        dumpProperties(testClass, properties);
    }


    private void dumpProperties(Object object, List<Property> properties) throws InvocationTargetException, IllegalAccessException
    {
        for (Property property : properties)
        {
            log.debug(MessageFormat.format("{0}: {1}", property.getName(), property.get(object)));
        }
    }


    @Test
    void testAllPropertiesOfWithPrivate() throws InvocationTargetException, IllegalAccessException
    {
        List<Property> properties = ReflectionUtils.allPropertiesOf(TestClass.class, true);
        log.debug(properties.toString());
        Assertions.assertThat(properties).hasSize(9);

        TestClass testClass = new TestClass();
        dumpProperties(testClass, properties);
    }


    @Test
    void testPropertiesOfWithoutPrivate() throws InvocationTargetException, IllegalAccessException
    {
        List<Property> properties = ReflectionUtils.propertiesOf(TestClass.class, false);
        log.debug(properties.toString());
        Assertions.assertThat(properties).hasSize(3);

        TestClass testClass = new TestClass();
        dumpProperties(testClass, properties);
    }


    @Test
    void testPropertiesOfWithPrivate() throws InvocationTargetException, IllegalAccessException
    {
        List<Property> properties = ReflectionUtils.propertiesOf(TestClass.class, true);
        log.debug(properties.toString());
        Assertions.assertThat(properties).hasSize(5);

        TestClass testClass = new TestClass();
        dumpProperties(testClass, properties);
    }

}
```

With that we can easily build another utility for the smart logging of input parameters which are passed to a REST or SOAP endpoint. I will describe this in the next article.

The above classes are available [here](https://github.com/nagypet/spvitamin/tree/3.3.3-1/spvitamin-core/src/main/java/hu/perit/spvitamin/core/reflection). Please note that the currently newest branch is the 3.3.3-1 which will be merged later into the master.