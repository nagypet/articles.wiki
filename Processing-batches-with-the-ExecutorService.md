If jobs need to be executed parallelly in multiple threads as fast as possible, the solution is based on the well known `ExecutorService`. Although this can be further developed to make it even more comfortable to use. That is why I am using 3 classes which improve the batch processing. `BatchJob`, `BatchProcessor` and `BatchJobStatus`. Why are they so great?

* The `process()` method of the `BatchProcessor` class is synchronous, so it is very easy to use.

* It performs the first job synchronously and all the others asynchronously. The great advantage of this approach is that in the event of a fatal error, it does not start all jobs, so we do not have to wait for a thousand jobs to run for a timeout, if already the connection to a remote server could not be established.

* It distinguishes between fatal error and individual error. In the case of a fatal error, the processing of the entire batch is interrupted, in the case of an individual error, only the given job runs on the error.

# How to use?
Create a class for your job to be executed and inherit from `BatchJob`.  This implements intern the `Callable` interface and calls the `execute()` method from within the thread context. Whenever the method `execute()` throws an exception the `isFatalException()` will be called to make a classification.

```Java
public class WarmUpJob extends BatchJob
{
    private String userName;
    private String password;
    private OnBaseAPIWithRetryHolder threadContextHolder;
    private WarmUpResult result;

    public WarmUpJob(String userName, String password, OnBaseAPIWithRetryHolder threadContextHolder, WarmUpResult result)
    {
        this.userName = userName;
        this.password = password;
        this.threadContextHolder = threadContextHolder;
        this.result = result;
    }

    @Override
    public boolean isFatalException(Throwable throwable)
    {
        return false;
    }


    @Override
    protected Boolean execute()
    {
        OBConnectionParams connectionParams = new OBConnectionParamsBuilder().userName(this.userName).password(this.password).build();

        try (Took took = new Took(false))
        {
            MySpecificContextKey contextKey = new MySpecificContextKey(connectionParams);
            OnBaseAPIWithRetry apiWithRetry = this.threadContextHolder.getContext(contextKey);
            if (!apiWithRetry.isAlive())
            {
                throw new OnBaseAPIException(OnBaseAPIException.Type.NotConnected, contextKey.getAppServerProperties().getUrl());
            }
            result.append(String.format("[%-15s] isAlive() took [%4d] ms with app server [%d] on [%-80s]",
                    StringUtils.right(contextKey.getThreadName(), 15),
                    took.getDuration(),
                    contextKey.getAppServerID() + 1,
                    StringUtils.right(contextKey.getAppServerProperties().getUrl(), 80)));
        }

        return false;
    }
}
```

Create a class for the processor and inherit from `BatchProcessor`.

```Java
public class WarmUpProcessor extends BatchProcessor
{
    private static WarmUpProcessor instance = new WarmUpProcessor();

    public static WarmUpProcessor getInstance()
    {
        return instance;
    }

    private WarmUpProcessor()
    {
        super(10); <== nr. of threads in the pool
    }

    public WarmUpResult processWarmUp(String userName, String password, OnBaseAPIWithRetryHolder threadContextHolder) throws ExecutionException, InterruptedException
    {
        List<BatchJob> jobList = new ArrayList<>();

        WarmUpResult result = new WarmUpResult();
        for (int i = 0; i < 100; i++)
        {
            jobList.add(new WarmUpJob(userName, password, threadContextHolder, result));
        }

        this.process(jobList);
        return result;
    }
}
```

To call the job 100 times synchronously:

```Java
WarmUpResult result = WarmUpProcessor.getInstance().processWarmUp(username, password, this.threadContextHolder);
```

[Sources on GitHub](https://github.com/nagypet/spvitamin/tree/master/spvitamin-core/src/main/java/hu/perit/spvitamin/core/batchprocessing)
