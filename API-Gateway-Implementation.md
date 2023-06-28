API Gateway Setup
> Dependencies
* spring-cloud-starter-gateway
* spring-cloud-starter-netflix-eureka-client
* Register with Eureka Server

How it works: API Gateway will fetch all the registered services from eureka server.

### URLS:
http://localhost:8082/catalog/wish?name=S --> http://localhost:9090/catalog-service/catalog/wish?name=KS

http://localhost:8081/cart/wish?name=KSwamy --> http://localhost:9090/cart-service/cart/wish?name=KSwamy

Individual Server URL: http://localhost:8082/catalog/add/123/123   --> http://localhost:9090/**catalog-service**/catalog/add/11/11
