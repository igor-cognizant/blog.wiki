[reference](https://docs.spring.io/spring-integration/docs/current/reference/html/)

**Inbound channel adapters** are used for **one-way** integration to bring data into the messaging application.   
**Inbound gateways** are used for a **bidirectional** integration flow, where some other system invokes the messaging application and receives a reply.

There are two types of inbound channel adapters:
* MessageProducers
* MessageSources. 

**MessageProducers** are termed "message-driven" i.e. they unilaterally produce messages in a completely asynchronous manner, as soon as they are started; examples are JMS message-driven adapter, TCP inbound channel adapter, IMAP Idle (mail) channel adapter, etc.

**MessageSources** on the other hand are polled - a poller with some trigger causes the framework to ask the source for a message; the trigger can be on a fixed rate, cron expression etc. Examples are the (S)FTP adapters, Mail inbound adapter (POP3. IMAP).

Gateways are two-way (request/reply).
* Inbound gateways are where some external system sends a request and Spring Integration replies.
* Outbound gateways are where Spring Integration makes the request and some external system replies.  

---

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