* **dev** for development: it focuses on ease of development and productivity
* **prod** for production: it focuses on performance and scalability
```
Gradle profiles are used at build time:  
./gradlew -Pprod bootJar  
Spring profiles work at run time.

```
JHipster comes with three additional profiles used as switches:  
**swagger** to enable swagger  
**no-liquibase** to disable liquibase  
**tls** to enable TLS security and use the HTTP/2 protocol (see the TLS and HTTP/2 documentation)

application.yml. -dev, -prod, -tls

```
@Configuration
@EnableReactiveMongoRepositories("com.refund.repository")
@Profile(JHipsterConstants.SPRING_PROFILE_CLOUD)
public class CloudDatabaseConfiguration extends AbstractCloudConfig
...
```

```
@Configuration
@EnableReactiveMongoRepositories("com.refund.repository")
@Profile("!" + JHipsterConstants.SPRING_PROFILE_CLOUD)
@Import(value = {MongoAutoConfiguration.class, MongoReactiveAutoConfiguration.class})
public class DatabaseConfiguration {
...
```

```
@Primary
@Profile(JHipsterConstants.SPRING_PROFILE_SWAGGER)
@Configuration
@EnableSwagger2WebFlux
public class SwaggerConfiguration {
...
```

