1. no manifest attribute in jar spring boot

**Solution:**
Add the below plug-in to the respective module and re-build.

<plugin>
        <groupId>org.springframework.boot</groupId>
	<artifactId>spring-boot-maven-plugin</artifactId>
</plugin>
