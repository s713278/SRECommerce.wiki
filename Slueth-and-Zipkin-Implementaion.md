Slueth: Its for implementing distributed tracing of an request processin in micro service architecture.
ZipKin: Its for visualize the traced information through UI

### Dependencies.
                 <dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-starter-sleuth</artifactId>
		</dependency>

### Add the below 2 for client application
                <dependency>
			<groupId>org.springframework.cloud</groupId>
			<artifactId>spring-cloud-sleuth-zipkin</artifactId>
		</dependency>

spring.zipkin.base-url = http://localhost:9411/

