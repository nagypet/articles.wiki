If jobs need to be executed parallelly in multiple threads as fast as possible, the solution is based on the well known `ExecutorService`. Although this can be further developed to make it even more comfortable to use. That is why I am using 3 classes which improve the batch processing. `BatchJob`, `BatchProcessor` and `BatchJobStatus`. Why are they so great?

* The `process()` method of the `BatchProcessor` class is synchronous, so it is very easy to use.

* It performs the first job synchronously and all the others asynchronously. The great advantage of this approach is that in the event of a fatal error, it does not start all jobs, so we do not have to wait for a thousand jobs to run for a timeout, if already the connection to a remote server could not be established.

* It distinguishes between fatal error and individual error. In the case of a fatal error, the processing of the entire batch is interrupted, in the case of an individual error, only the given job runs on the error.

# How to use?
Create a class for your job to be executed and inherit from `BatchJob`.  This implements intern the `Callable` interface and calls the `execute()` method from within the thread context. Whenever the method `execute()` throws an exception the `isFatalException()` will be called to make a classification.

```Java
@Slf4j
@Getter
public class MyJob extends BatchJob
{
    private final Random random = new Random();
    private boolean success = false;

    @Override
    protected Boolean execute() throws Exception
    {
        log.debug("processing job");
        TimeUnit.MILLISECONDS.sleep(100);
        if (random.nextInt(100) < 10)
        {
            throw new ProcessingException("not found!");
        }
        this.success = true;
        return null;
    }


    @Override
    public boolean isFatalException(Throwable ex)
    {
        return !(ex instanceof ProcessingException);
    }
}
```

Create a class for the processor and inherit from `BatchProcessor`.

```Java
public class MyBatchProcessor extends BatchProcessor
{
    public MyBatchProcessor()
    {
        super(10); <== Thread pool size
    }

    public long processManyJobs()
    {
        List<MyJob> jobs = new ArrayList<>();
        for (int i = 0; i < 1000; i++)
        {
            jobs.add(new MyJob());
        }

        try
        {
            super.process(jobs);
            return jobs.stream().filter(MyJob::isSuccess).count();
        }
        catch (ExecutionException e)
        {
            throw new RuntimeException(e);
        }
        catch (InterruptedException e)
        {
            Thread.currentThread().interrupt();
            throw new RuntimeException(e);
        }
    }
}
```

Test:

```Java
@Slf4j
class MyBatchProcessorTest
{
    @Test
    void test()
    {
        MyBatchProcessor myBatchProcessor = new MyBatchProcessor();
        try (Took took = new Took())
        {
            long processed = myBatchProcessor.processManyJobs();
            log.debug("{} jobs succeeded", processed);
        }
    }
}
```

```
07:37:19.930 [Test worker] DEBUG hu.perit.spvitamin.core.batchprocessing.BatchProcessor - Processing done.
07:37:19.932 [Test worker] DEBUG samples.batchprocessor.MyBatchProcessorTest - 898 jobs succeeded
07:37:19.934 [Test worker] DEBUG hu.perit.spvitamin.core.took.Took - s.MyBatchProcessorTest.test() took 11188 ms. Start time: 2023-10-28 07:37:08.746, end time: 2023-10-28 07:37:19.934
```

[Totorial](https://github.com/nagypet/spvitamin-tutorial/blob/master/src/main/java/samples/batchprocessor)
[spvitamin](https://github.com/nagypet/spvitamin/tree/master/spvitamin-core/src/main/java/hu/perit/spvitamin/core/batchprocessing)