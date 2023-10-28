When I first came across the concept of checked exceptions, I became very enthusiastic. Later, when I had to implement a lot of web services in a project and used spring boot, I saw that they also have their own problems.

Today, I think you can use a checked exception, but you really have to think about where? What do we use the different types of exceptions for?

# RuntimeException and subclasses
Those are mostly events, which are unexpected at that time, and you as a programmer cannot do anything to mitigate the problem. The most you can do is, to log the problem, and notify the user in an appropriate way. This kind of exception interrupts the execution of the current task.

# Exception and subclasses
You, as a developer, want to draw your colleague’s attention to handling the exception. For example, because failure to handling it would lead to the program crash or it would display a technical error message to the user with the whole stack trace, which is just inappropriate.

For example, in one project, I used a complicated framework in which I practically didn’t have to worry about exceptions, only in one place, when calling a lower-level service. Here, however, there may have been many different exceptions, such as the usual connection problems, permission problems, and so on. We mustn’t forget enclose the service call in try-catch because otherwise the framework threw a very scary error message. In that case I have decided to declare a checked exception, and each service call threw such an exception. I have even wrapped all `RuntimeExceptions` within the service calls, and I transformed these into the new checked exception. The caller only had to deal with this single checked exception, and that was pretty much it. 

So these can be used, but as soon as we notice that during the development we keep catching the checked exceptions thrown by ourselves and convert it to unckecked, it is a clear sign that the particular exception would be better if it were unchecked.

But the biggest problem is that in an AOP-like environment where we use proxies and invoke specific methods with `invoke()`, each checked exception will have to be converted one by one, while handling of `RuntimeExceptions` can be made simultaneously. The dynamic `invoke()` throws an InvocationTargetException into which all exceptions are wrapped. Consider the following example.

Here I had to implement a retry mechanism within an existing API. Some of the API functions threw a checked exception. I solved the retry by implementing a new method: `invokeUnityAPIFunctionWithRetry()`, in which I solved the repeated call of functions. Then from the original API methods such as e.g. `readDocument()`, `updateDocument()`, `deleteDocument()`, `queryDocument()` I called this new method so I could avoid code duplication.

```java
public interface Invoker {

    default Object invoke(Object target, String name, Object... args) throws InvocationTargetException {
        Objects.requireNonNull(target, "Invocation target is 'null'!");

        try {
            Class<?>[] argTypes = ClassUtils.toClass(args);
            Object retVal = FixedMethodUtils.invokeMethod(target, true, name, args);
            Method method = FixedMethodUtils.getMatchingMethod(target.getClass(), name, argTypes);
            if (method != null) {
                Class<?> returnType = method.getReturnType();
                if (retVal == null && returnType != Void.TYPE && returnType.isPrimitive()) {
                    throw new RuntimeException("Null return value does not match primitive return type for: " + method);
                }
            }

            return retVal;
        }
        catch (NoSuchMethodException | IllegalAccessException e) {
            return ServerException.throwFrom(e);
        }
    }

    static String getMyMethodName() {
        StackTraceElement stackTraceElement = Thread.currentThread().getStackTrace()[2];
        return stackTraceElement.getMethodName();
    }
}
```
[Source](https://github.com/nagypet/spvitamin/tree/master/spvitamin-core/src/main/java/hu/perit/spvitamin/core/invoker)  

The above interface can be used to dynamically invoke a method of a class by its name. 

```java
public class OnBaseAPIWithRetry extends implements OnBaseAPIREST, Invoker
{
    @Override
    public synchronized InputStream readDocument(String processID, long docID, int revisionID) throws IOException, OnBaseAPISessionNotFoundException, OnBaseAPIDocumentNotFoundException
    {
        return this.invokeUnityAPIFunctionWithRetry(Invoker.getMyMethodName(), processID, docID, revisionID);
    }


    @Override
    public synchronized void updateDocument(String processID, long docID, List<OBKeyword> keywords, ContentStream content, String comment) throws CloneNotSupportedException, ParseException, IOException, OnBaseAPILockingException, OnBaseAPISessionNotFoundException, OnBaseAPIDocumentNotFoundException
    {
        this.invokeUnityAPIFunctionWithRetry(Invoker.getMyMethodName(), processID, docID, keywords, content, comment);
    }


    @Override
    public synchronized void deleteDocument(String processID, long docID, DeleteTypes deleteType) throws OnBaseAPILockingException, OnBaseAPISessionNotFoundException, OnBaseAPIDocumentNotFoundException
    {
        this.invokeUnityAPIFunctionWithRetry(Invoker.getMyMethodName(), processID, docID, deleteType);
    }


    @Override
    public synchronized List<OBDocumentRef> queryDocument(String processID, String documentTypeName, Map<String, String> criteria, int limit) throws OnBaseAPISessionNotFoundException
    {
        try
        {
            return this.invokeUnityAPIFunctionWithRetry(Invoker.getMyMethodName(), processID, documentTypeName, criteria, limit);
        }
        catch (OnBaseAPIDocumentNotFoundException e)
        {
            // will not occur
            return ServerException.throwFrom(e);
        }
    }


	...
	
    private <T> T invokeUnityAPIFunctionWithRetry(String name, Object... args) throws OnBaseAPIDocumentNotFoundException
    {
        int retryCounter = 0;
        long startTimeMillis = System.currentTimeMillis();
        while (true)
        {
            try (ActivityLock lock = new ActivityLock(this))
            {
                return this.invokeUnityApiFunctionConvertException(name, args);
            }
            catch (RuntimeException e)
            {
                this.relaxRuntimeException(e, ++retryCounter, startTimeMillis, Utils.getContext(args));
            }
            catch (OnBaseAPISessionNotFoundException e)
            {
                this.relaxOnBaseAPISessionNotFoundException(e, ++retryCounter, startTimeMillis);
            }
            catch (IOException e)
            {
                this.relaxIoException(e, ++retryCounter, startTimeMillis);
            }
        }
    }


    private <T> T invokeUnityApiFunctionConvertException(String name, Object... args) throws OnBaseAPISessionNotFoundException, OnBaseAPIDocumentNotFoundException, IOException
    {
        try
        {
            return (T) this.invoke(this.api, name, args);
        }
        catch (InvocationTargetException ex)
        {
            Throwable rootCause = ex.getTargetException();

            if (rootCause instanceof OnBaseAPIException)
            {
                throw (OnBaseAPIException)rootCause;
            }
            else if (rootCause instanceof OnBaseAPISessionNotFoundException) <== Checked exception
            {
                throw (OnBaseAPISessionNotFoundException)rootCause;
            }
            else if (rootCause instanceof OnBaseAPIDocumentNotFoundException) <== Checked exception
            {
                throw (OnBaseAPIDocumentNotFoundException)rootCause;
            }
            else if (rootCause instanceof IOException) <== Checked exception
            {
                throw (IOException)rootCause;
            }

            return ServerException.throwFrom(rootCause);
        }
    }
```

You can already see what the problem is. Since `OnBaseAPIDocumentNotFoundException` is a checked one, the general `invokeUnityAPIFunctionWithRetry()` method had to declare this exception, although not all original methods threw such an exception. Check the implementation of the `queryDocument()` method. It catches this kind of exception, because I had to comply with the given interface which did not declared a `OnBaseAPIDocumentNotFoundException` at the `queryDocument()` method.

# A good example of checked exception
As we have seen, the checked exception is generally to be avoided, but there are still cases where their use is justified.

For example, consider the following code.
```java
public interface AddressService
{
    AddressEntity find(Long id);
}
```

The problem with this solution is that the interface doesn't show what happens if the id you specify doesn't exist in the database? Does it return null or throw an exception? There is two solutions of this problem:

```java
public interface AddressService
{
    Optional<AddressEntity> find1(Long id);
    AddressEntity find2(Long id) throws ResourceNotFoundException;
}
```
The [ResourceNotFoundException](https://github.com/nagypet/spvitamin/blob/master/spvitamin-spring-general/src/main/java/hu/perit/spvitamin/spring/exception/ResourceNotFoundException.java) in the above example is a checked exception. So you have to write it out in the declaration, but that way everyone can see that our function will throw an exception if the record is not found.
See the other commonly used exceptions in the [spvitamin-spring-general](https://github.com/nagypet/spvitamin/tree/master/spvitamin-spring-general/src/main/java/hu/perit/spvitamin/spring/exception) module.