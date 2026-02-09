# -------- BUILD STAGE --------
FROM maven:3.9-eclipse-temurin-21-jammy AS build

WORKDIR /build

# Copy Maven wrapper and POM for caching dependencies
COPY pom.xml .
COPY mvnw .
COPY .mvn .mvn

RUN ./mvnw dependency:go-offline -B

# Copy source code
COPY src src

# Build the fat JAR
RUN ./mvnw package -DskipTests

# -------- RUNTIME STAGE --------
FROM eclipse-temurin:21-jre-jammy

WORKDIR /app

# Create non-root user
RUN useradd -m -d /app appuser

# Copy JAR from build stage
COPY --from=build /build/target/*.jar app.jar
RUN chown appuser:appuser app.jar

USER appuser

EXPOSE 8080

ENV SPRING_PROFILES_ACTIVE=prod

ENTRYPOINT ["java", "-jar", "/app/app.jar"]

