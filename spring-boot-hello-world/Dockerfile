FROM eclipse-temurin:25-jdk-alpine
WORKDIR /app
COPY build/libs/spring-boot-hello-world-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
