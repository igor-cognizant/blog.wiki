["cloud" profile](https://spring.io/blog/2015/04/27/binding-to-data-services-with-spring-boot-in-cloud-foundry). 

Run in “cloud” profile and provide some environment variables to simulate running in Cloud Foundry and binding to a MySQL service:
```
VCAP_APPLICATION={"name":"application","instance_id":"FOO"}
VCAP_SERVICES={"mysql":[{"name":"mysql","tags":["mysql"],"credentials":{"uri":"mysql://root:root@localhost/test"}}]}
```

[Spring Cloud Connectors](https://cloud.spring.io/spring-cloud-connectors/)