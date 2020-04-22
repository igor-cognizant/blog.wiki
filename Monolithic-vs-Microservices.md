**Upgrading:**
```
1. SOA (Service-oriented architecture):
  WebServices:
    - Monolithic:
        - URI_1:
            - end-point_1
            - end-point_2
            - ....
            - end-point_n

    - Microservices:
         - URI_1
           - end-point_1.1
           - end-point_1.2

         - URI_2
           - end-point_2.1
           - end-point_2.2
         - ....

2. Scaling:
     - Vertical
         - Monolithic -> MONOLITHIC
     
     - Clustering
         - Monolithic + Monolithic + Monolithic

     - Horizontal
        - end-point_3 + end-point_3 + ...

3. Service Registry and Discovery
     - "Hardcoded"
     - UAA gate <------------------------
     - Eureka/Consul
     - Service mesh
        - Istio
        - Mulesoft
     - API managemenet
        - APIGEE 
         
```
**Degrading:**   
```
  Single point of entry for all microservices
     - == Monolithic
     - == Single point of failure  
```
