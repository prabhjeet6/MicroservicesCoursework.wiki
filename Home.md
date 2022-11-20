https://wso2.com/whitepapers/microservices-in-practice-key-architectural-concepts-of-an-msa/#71 https://www.edureka.co/blog/microservices-design-patterns https://www.youtube.com/watch?v=o36vWQCRrp0 https://www.youtube.com/c/JavaBrainsChannel/playlists?view=50&sort=dd&shelf_id=4

Fault Tolerance: Determines tolerance of a system to a fault (The whole system goes down | Part of system goes down | there is mechanism to handle the fault so that there is no perceived impact ) Resilience: How many faults can a system tolerate.

Spring Cloud Technologies for implementing different Patterns of MSA. Netflix Eureka: Service discovery and Service registry for resilient mid-tier load balancing and failover. Uses Client side Service discovery. Microservices are marked as Eureka Client by providing Eureka Client dependency and a separate Eureka discovery server is maintained with Eureka server dependency. Please note that both Eureka Clients and Eureka Servers can have multiple instances running.

What happens if discovery server is down? Eureka's High Availability is achieved at two levels:

Eureka can be deployed as a cluster of servers. In case, one of these Eureka discovery servers crash, clients can still connect to the remaining Eureka servers and discover other services.

Client Side Caching: Clients retrieve and cache registry information from Eureka server. In case all Eureka servers crash, clients still posses the last healthy snapshot of the registry by default.

We can have multiple instances of microservices running and have them load balanced in order to avoid having a single instance of microservice running, which going down may result in a fault.

Eureka Clients send heartbeats to let the Eureka discovery server know that they are alive.

If a particular microservice is slow, It can lead to other microservices being slow. This can happen because an application(Microservice) running on a webserver can handle a finite number of requests in the form of threads in its thread pool. if a microservice's API is calling a slow microservice and an efficient microservice too, then, the threads with requests going to slow microservice will not be released on time causing the thread pool to fill and in turn the efficient microservice will have to wait for making a request and getting a thread allocated for its request, hence making it slow too.

A possible solution to the above problem is using timeouts: Cancel the requests that take longer than a defined timeout

Example:

@LoadBalanced @Bean public RestTemplate getRestTemplate() { HttpComponentsClientHttpRequestFactory clientHttpRequestFactory = new HttpComponentsClientHttpRequestFactory(); clientHttpRequestFactory.setConnectTimeout(3000); // setting 3 seconds time out in HttpComponentsClientHttpRequestFactory reference and passing it to RestTemplate return new RestTemplate(clientHttpRequestFactory); } While the above solution is handy, It does not particularly solve the problem in scenarios where the rate of requests from slow microservice are more than the rate at which requests are getting timed out. Here the concept of Circuit breaker Pattern comes in.

Circuit Breaker Pattern: The Calling Microservice detects the slow response/issue. Deactivates the problem component so that it does not affect the downstream services .Provides a fall back response (Cached or Hardcoded).

Parameters to consider for when the circuit should break.

Last N requests to consider. How many of the N requests should fail. Request timeout duration. Spring Cloud uses Netflix Hystrix as technology to implement circuit breaker Pattern.

We need to separate out microservice calls and their fallback methods into their separate classes annotated with @Service respectively as when Spring calls and API wrapped with Hystrix, it gets the Hystrix's proxy instance and it is able to call the fallback method, but, in this particular case, two Hystrix circuit breakers were present in the same API class. When Spring calls the API, it gets the API instance instead of Hystrix proxy,(probably, because it is not able to decide as to which of the two Hystrix circuit breakers will create proxy instance here to be returned to the external call ) which is not able to call fallback methods.

Below is an example of configuring Hystrix and using Bulk Head Pattern `

@HystrixCommand(fallbackMethod = "getFallbackUserRating",

		  // Configuring Hystrix Properties to implement Bulk Head Pattern. According to
		 // Bulk Head Pattern, We create separate thread pools for each micro-service
		// restTemplate calls, so, that the slow microservice does not consume all
	       // threads rendering normal service to eventually become slow due to thread pool
	      // getting consumed due to slow service.Instead it has its separate thread pool.
		 
		threadPoolKey = "UserRatingPool", threadPoolProperties = {
				// number of concurrent threads microservice call allows
				@HystrixProperty(name = "coreSize", value = "20"),
				// number of requests Queued in buffer
				@HystrixProperty(name = "maxQueueSize", value = "10")

		}, // configuring Hystrix using commandProperties.
                     commandProperties = { @HystrixProperty(name = "circuitBreaker.requestVolumeThreshold", value = "5"),
				@HystrixProperty(name = "circuitBreaker.errorThresholdPercentage", value = "50"),
				@HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds", value = "5000") })
public UserRating getUserRating(String userId) {
    ...
   }https://wso2.com/whitepapers/microservices-in-practice-key-architectural-concepts-of-an-msa/#71 https://www.edureka.co/blog/microservices-design-patterns https://www.youtube.com/watch?v=o36vWQCRrp0 https://www.youtube.com/c/JavaBrainsChannel/playlists?view=50&sort=dd&shelf_id=4

Fault Tolerance: Determines tolerance of a system to a fault (The whole system goes down | Part of system goes down | there is mechanism to handle the fault so that there is no perceived impact ) Resilience: How many faults can a system tolerate.

Spring Cloud Technologies for implementing different Patterns of MSA. Netflix Eureka: Service discovery and Service registry for resilient mid-tier load balancing and failover. Uses Client side Service discovery. Microservices are marked as Eureka Client by providing Eureka Client dependency and a separate Eureka discovery server is maintained with Eureka server dependency. Please note that both Eureka Clients and Eureka Servers can have multiple instances running.

What happens if discovery server is down? Eureka's High Availability is achieved at two levels:

Eureka can be deployed as a cluster of servers. In case, one of these Eureka discovery servers crash, clients can still connect to the remaining Eureka servers and discover other services.

Client Side Caching: Clients retrieve and cache registry information from Eureka server. In case all Eureka servers crash, clients still posses the last healthy snapshot of the registry by default.

We can have multiple instances of microservices running and have them load balanced in order to avoid having a single instance of microservice running, which going down may result in a fault.

Eureka Clients send heartbeats to let the Eureka discovery server know that they are alive.

If a particular microservice is slow, It can lead to other microservices being slow. This can happen because an application(Microservice) running on a webserver can handle a finite number of requests in the form of threads in its thread pool. if a microservice's API is calling a slow microservice and an efficient microservice too, then, the threads with requests going to slow microservice will not be released on time causing the thread pool to fill and in turn the efficient microservice will have to wait for making a request and getting a thread allocated for its request, hence making it slow too.

A possible solution to the above problem is using timeouts: Cancel the requests that take longer than a defined timeout

Example:

@LoadBalanced @Bean public RestTemplate getRestTemplate() { HttpComponentsClientHttpRequestFactory clientHttpRequestFactory = new HttpComponentsClientHttpRequestFactory(); clientHttpRequestFactory.setConnectTimeout(3000); // setting 3 seconds time out in HttpComponentsClientHttpRequestFactory reference and passing it to RestTemplate return new RestTemplate(clientHttpRequestFactory); } While the above solution is handy, It does not particularly solve the problem in scenarios where the rate of requests from slow microservice are more than the rate at which requests are getting timed out. Here the concept of Circuit breaker Pattern comes in.

Circuit Breaker Pattern: The Calling Microservice detects the slow response/issue. Deactivates the problem component so that it does not affect the downstream services .Provides a fall back response (Cached or Hardcoded).

Parameters to consider for when the circuit should break.

Last N requests to consider. How many of the N requests should fail. Request timeout duration. Spring Cloud uses Netflix Hystrix as technology to implement circuit breaker Pattern.

We need to separate out microservice calls and their fallback methods into their separate classes annotated with @Service respectively as when Spring calls and API wrapped with Hystrix, it gets the Hystrix's proxy instance and it is able to call the fallback method, but, in this particular case, two Hystrix circuit breakers were present in the same API class. When Spring calls the API, it gets the API instance instead of Hystrix proxy,(probably, because it is not able to decide as to which of the two Hystrix circuit breakers will create proxy instance here to be returned to the external call ) which is not able to call fallback methods.

Below is an example of configuring Hystrix and using Bulk Head Pattern `
```
/@HystrixCommand(fallbackMethod = "getFallbackUserRating",

		  // Configuring Hystrix Properties to implement Bulk Head Pattern. According to
		 // Bulk Head Pattern, We create separate thread pools for each micro-service
		// restTemplate calls, so, that the slow microservice does not consume all
	       // threads rendering normal service to eventually become slow due to thread pool
	      // getting consumed due to slow service.Instead it has its separate thread pool.
		 
		threadPoolKey = "UserRatingPool", threadPoolProperties = {
				// number of concurrent threads microservice call allows
				@HystrixProperty(name = "coreSize", value = "20"),
				// number of requests Queued in buffer
				@HystrixProperty(name = "maxQueueSize", value = "10")

		}, // configuring Hystrix using commandProperties.
                     commandProperties = { @HystrixProperty(name = "circuitBreaker.requestVolumeThreshold", value = "5"),
				@HystrixProperty(name = "circuitBreaker.errorThresholdPercentage", value = "50"),
				@HystrixProperty(name = "circuitBreaker.sleepWindowInMilliseconds", value = "5000") })
public UserRating getUserRating(String userId) {
    ...
   }```