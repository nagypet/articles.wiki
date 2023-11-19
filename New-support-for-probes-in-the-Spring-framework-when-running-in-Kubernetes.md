# Enabling probes
If you keep sending requests to a microservice while it is being deployed, you will receive some failed responses. The reason is, the `readinessProbe` goes to `UP` to soon, as the microservice is not yet ready to receive requests. Normally we use in the Kubernetes config, something like this:

```yaml
readinessProbe:
  httpGet:
    path: /actuator/health/readiness
    port: 8080
    scheme: HTTP
  initialDelaySeconds: 30
  periodSeconds: 10
  timeoutSeconds: 5
livenessProbe:
  failureThreshold: 3
  httpGet:
    path: /actuator/health/liveness
    port: 8080
    scheme: HTTP
  periodSeconds: 300
  timeoutSeconds: 10
startupProbe:
  failureThreshold: 30
  httpGet:
    path: /actuator/health/startup
    port: 8080
    scheme: HTTP
  periodSeconds: 10
```

But there is a solution: we can use the built-in support from the spring framework. We only have to put these lines into the application.yaml:
```yaml
management:
  endpoints:
    jmx:
      exposure:
        exclude: "*"
    web:
      exposure:
        include: "ping, health, info, prometheus, metrics, refresh"
  health:
    db:
      enabled: true
    diskspace:
      enabled: true
  endpoint:
    refresh:
      enabled: true
    health:
      probes:
        enabled: true # <== This one does the magic!
      show-details: always
      cache:
        time-to-live: 60s
      group:
        startup:
          include: "ping, db, diskSpace"
        readiness:
          include: "ping, readinessState"
        liveness:
          include: "ping, livenessState"
```

To check the effect, I have used a listener:
```java
@Component
@Slf4j
public class AvailabilityListener
{
    @EventListener
    public void onLiveness(AvailabilityChangeEvent<LivenessState> event)
    {
        log.info("Liveness state changed to {}", event.getState());
    }

    @EventListener
    public void onReadiness(AvailabilityChangeEvent<ReadinessState> event)
    {
        log.info("Readiness state changed to {}", event.getState());
    }
}
```

```
2023-11-19 07:05:55.041 INFO  --- [11004:main      ] Main                            51 : Starting Main using Java 17.0.7 with PID 11004 (C:\np\dev\...)
2023-11-19 07:05:55.046 DEBUG --- [11004:main      ] Main                            52 : Running with Spring Boot v3.1.1, Spring v6.0.10
2023-11-19 07:05:55.047 INFO  --- [11004:main      ] Main                           640 : The following 1 profile is active: "local"
2023-11-19 07:05:56.827 INFO  --- [11004:main      ] TomcatWebServer                108 : Tomcat initialized with port(s): 8406 (http)
2023-11-19 07:05:57.034 INFO  --- [11004:main      ] ectionAddressAutoConfiguration  15 : Registering client address filter
2023-11-19 07:06:01.107 INFO  --- [11004:main      ] TomcatWebServer                220 : Tomcat started on port(s): 8406 (http) with context path ''
2023-11-19 07:06:01.231 INFO  --- [11004:main      ] Main                            57 : Started Main in 6.744 seconds (process running for 7.795)
2023-11-19 07:06:01.239 INFO  --- [11004:main      ] AvailabilityListener            17 : Liveness state changed to CORRECT
2023-11-19 07:06:01.240 INFO  --- [11004:main      ] AvailabilityListener            23 : Readiness state changed to ACCEPTING_TRAFFIC
```

As it seems, the readiness state goes to UP only after Tomcat has been started, and the microservice is in fact ready to accept traffic.

Also at shutdown this just works perfectly:
```
Disconnected from the target VM, address: '127.0.0.1:55653', transport: 'socket'
2023-11-19 07:11:45.324 INFO  --- [11004:utdownHook] AvailabilityListener            23 : Readiness state changed to REFUSING_TRAFFIC
2023-11-19 07:11:45.327 INFO  --- [11004:utdownHook] GracefulShutdown                53 : Commencing graceful shutdown. Waiting for active requests to complete
2023-11-19 07:11:45.334 INFO  --- [11004:t-shutdown] GracefulShutdown                78 : Graceful shutdown complete
```