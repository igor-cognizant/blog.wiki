Spring Data MongoDB has been updated to leverage the reactive programming model introduced in Spring Framework 5.  
This was followed by support for reactive data access for NoSQL databases such as **MongoDB**, **Cassandra**, and **Redis**.  


**Asynchronous Database Access**   
[ADBA])https://blogs.oracle.com/java/jdbc-next:-a-new-asynchronous-api-for-connecting-to-a-database)

[Reactiverse’s reactive-pg-client](https://github.com/eclipse-vertx/vertx-sql-client)

**Reactive Relational Database Connectivity**  
[R2DBC](https://www.baeldung.com/r2dbc)  

r2dbc:h2:mem://./testdb
```
* r2dbc: Fixed-scheme identifier for R2DBC URLs — another valid scheme is rd2bcs, used for SSL-secured connections
* h2: Driver identifier used to locate the appropriate connection factory
* mem: Driver-specific protocol — in our case, this corresponds to an in-memory database
* //./testdb: Driver-specific string, usually containing host, database, and any additional options
```


