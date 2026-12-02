
# Stage 1: Build the application
FROM eclipse-temurin:21-jdk AS build

WORKDIR /app

COPY .mvn/ .mvn/
COPY mvnw pom.xml ./

RUN chmod +x mvnw
RUN ./mvnw -B dependency:go-offline

COPY src ./src

RUN ./mvnw -B clean package -DskipTests


# Stage 2: Run the application
FROM eclipse-temurin:21-jre

WORKDIR /app

# Copy the generated WAR file
COPY --from=build /app/target/*.war app.war

EXPOSE 10000

# Start the Spring Boot application
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=65.0", "-jar", "app.war"]
