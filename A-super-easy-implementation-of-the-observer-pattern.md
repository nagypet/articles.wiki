Observers can subscribe to an event and may be notified whenever the event is fired.

```Java
@Slf4j
public class Event<T> {

    private final AtomicInteger lastId = new AtomicInteger(0);
    private final Map<Integer, Consumer<T>> subscribers = new HashMap<>();

    public Subscription subscribe(Consumer<T> subscriber) {
        Subscription subscription = new Subscription(this, this.lastId.incrementAndGet());
        synchronized (this) {
            this.subscribers.put(subscription.id, subscriber);
        }
        return subscription;
    }


    public synchronized void fire(T args) {
        try {
            for (Consumer<T> subscriber : this.subscribers.values()) {
                subscriber.accept(args);
            }
        } catch (Exception ex) {
            log.error(StackTracer.toString(ex));
        }
    }


    public class Subscription implements AutoCloseable {

        private Event<T> event;
        private int id;

        public Subscription(Event<T> event, int id) {
            this.event = event;
            this.id = id;
        }

        @Override
        public void close() /*throws Exception*/ {
            event.subscribers.remove(this.id);
        }
    }
}
```

# Usage

## Observable

```Java
public class ExplorationInterfaceJob extends GeneralInterfaceJob
{
    public static final Event<InterfaceJobEventParams> EXPLORATION_STARTED_EVENT = new Event<>();
    public static final Event<InterfaceJobEventParams> EXPLORATION_ENDED_EVENT = new Event<>();
    
    @Override
    public Integer call()
    {
        try
        {
            EXPLORATION_STARTED_EVENT.fire(this.getInterfaceJobStartedEventParams());
            this.doExploration();
            EXPLORATION_ENDED_EVENT.fire(this.getInterfaceJobEndedEventParams(EventParams.Level.INFO, null));
        }
        catch (InterruptedException ex)
        {
            Thread.currentThread().interrupt();
            log.info(ex);
            this.cancelExploration();
            EXPLORATION_ENDED_EVENT.fire(this.getInterfaceJobEndedEventParams(EventParams.Level.INFO, ex));
        }
        catch (RuntimeException | ExecutionException ex)
        {
            log.error(StackTracer.toString(ex));
            EXPLORATION_ENDED_EVENT.fire(this.getInterfaceJobEndedEventParams(EventParams.Level.ERROR, ex));
        }
        finally
        {
            log.info(String.format("%s for %d finished!", this.operation.name(), this.interfaceStatusRecordID));
        }

        return 0;
    }
```

## Observer

```Java
class EventObserverExploration extends EventObserverBase
{
    EventObserverExploration(EmailSender emailSender)
    {
        super(emailSender);
    }

    @PostConstruct
    private void init()
    {
        ExplorationInterfaceJob.EXPLORATION_STARTED_EVENT.subscribe(this::explorationStartedEventFired);
        ExplorationInterfaceJob.EXPLORATION_ENDED_EVENT.subscribe(this::explorationEndedEventFired);
    }


    private void explorationStartedEventFired(InterfaceJobEventParams eventParams)
    {
        ConfigCache config = ConfigCache.getInstance();
        if (this.shouldSendThis(config.getMailSenderEmailExplorationStarted(), eventParams.level))
        {
            this.sendMail(
                    this.convertLevel(eventParams),
                    this.getMessageSubject(eventParams, true),
                    this.getMessageBody(eventParams, this.getMessageSubject(eventParams, true), this.getTitle(this.convertLevel(eventParams))));
        }
    }


    private void explorationEndedEventFired(InterfaceJobEventParams eventParams)
    {
        ConfigCache config = ConfigCache.getInstance();
        if (this.shouldSendThis(config.getMailSenderEmailExplorationEnded(), eventParams.level))
        {
            this.sendMail(
                    this.convertLevel(eventParams),
                    this.getMessageSubject(eventParams, false),
                    this.getMessageBody(eventParams, this.getMessageSubject(eventParams, false), this.getTitle(this.convertLevel(eventParams))));
        }
    }
}
```

Please keep in mind, that the returned `Subscription` have to be closed, otherwise [memory leak](https://github.com/nagypet/articles/wiki/Memory-leak-in-Java) may occur.

[Sources on GitHub](https://github.com/nagypet/spvitamin/tree/master/spvitamin-core/src/main/java/hu/perit/spvitamin/core/event)