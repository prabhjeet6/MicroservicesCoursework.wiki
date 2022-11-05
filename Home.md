Reading List

https://wso2.com/whitepapers/microservices-in-practice-key-architectural-concepts-of-an-msa/#71
https://www.edureka.co/blog/microservices-design-patterns
https://www.youtube.com/watch?v=o36vWQCRrp0
https://www.youtube.com/c/JavaBrainsChannel/playlists?view=50&sort=dd&shelf_id=4

Fault Tolerance: Determines tolerance of a system to a fault (The whole system goes down | Part of system goes down | there is mechanism to handle the fault so that there is no perceived impact )
Resilience: How many faults can a system tolerate.

Spring Cloud Technologies for implementing different Patterns of MSA.
Netflix Eureka: Service discovery and Service registry for resilient mid-tier load balancing and failover. Uses Client side Service discovery. Microservices are marked as   Eureka Client by providing Eureka Client dependency and a separate Eureka discovery server is maintained with Eureka server dependency. Please note that both Eureka Clients and Eureka Servers can have multiple instances running. 

We can have multiple instances of microservices running and have them load balanced in order to avoid   having a single instance of microservice running, which going down may result in a fault. 
