If you keep sending requests to a microservice while it is being deployed, one will receive some failed responses. The reason is, that the readinessProbe goes to UP to soon, as the microservice is not yet ready to receive requests. 

But there is a solution