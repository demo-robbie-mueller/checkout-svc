# Runtime image for checkout-api
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /src
COPY . .
RUN mvn -q -DskipTests package

FROM eclipse-temurin:21.0.13_11-jre
WORKDIR /app
COPY --from=build /src/target/*.jar /app/checkout-api.jar
EXPOSE 8080
USER 10001
ENTRYPOINT ["java", "-XX:+UseContainerSupport", "-jar", "/app/checkout-api.jar"]
