[reference](https://docs.spring.io/spring-integration/docs/current/reference/html/)

Inbound channel adapters are used for one-way integration to bring data into the messaging application.   
Inbound gateways are used for a bidirectional integration flow, where some other system invokes the messaging application and receives a reply.

[labs](https://www.intertech.com/Blog/wp-content/uploads/2014/09/Lab8-Gateways.pdf)

[stream](https://spring.io/blog/2019/10/14/spring-cloud-stream-demystified-and-simplified)
[functional](https://spring.io/blog/2019/10/17/spring-cloud-stream-functional-and-reactive)

how can we still benefit from all the features of Spring Integration in the world of functional Spring Cloud Stream?

[starters](https://docs.spring.io/spring-cloud-stream-app-starters/docs/Einstein.BUILD-SNAPSHOT/reference/htmlsingle/)

* connectors (sources, processors, and sinks) for a variety of middleware technologies including message brokers, storage (relational, non-relational, filesystem);
* adapters for various network protocols;
* generic processors that can be customized via Spring Expression Language (SpEL) or scripting.

All starters are named following the convention: 
```
spring-cloud-starter-stream-<type>-<functionality>
```
For example:
```
spring-cloud-starter-stream-source-file
```