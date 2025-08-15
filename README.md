# FirstMicroservice Project

This project is a hands-on implementation of a microservices architecture using Java, Spring Boot, and Spring Cloud. It is designed for learning and experimentation with distributed systems, service discovery, and API gateway patterns.

## Project Structure

- **api-gateway**: Routes client requests to backend services using Spring Cloud Gateway. Handles service discovery and request forwarding.
- **question-service**: Microservice responsible for managing questions. Includes REST endpoints for CRUD operations on questions.
- **quiz-service**: Microservice responsible for managing quizzes. Handles quiz creation, question assignment, and result calculation.
- **service-registry**: Eureka server for service registration and discovery, enabling dynamic lookup of service instances.

## Technologies Used
- Java 21
- Spring Boot 3.5.x
- Spring Cloud 2025.x
- Spring Cloud Gateway
- Eureka (Netflix Service Registry)
- Maven
- PostgreSQL (for service data persistence)

## How to Run
1. **Start the service-registry**
   - Navigate to `service-registry` and run: `./mvnw spring-boot:run`
2. **Start the question-service and quiz-service**
   - In separate terminals, navigate to each service folder and run: `./mvnw spring-boot:run`
3. **Start the api-gateway**
   - Navigate to `api-gateway` and run: `./mvnw spring-boot:run`
4. **Access the Eureka dashboard**
   - Visit [http://localhost:8761](http://localhost:8761) to see registered services.
5. **Test the API Gateway**
   - Example: `GET http://localhost:8765/quiz-service/quiz/get/1`

## Key Features
- Service registration and discovery with Eureka
- Centralized API Gateway for routing and filtering
- Modular microservice design for scalability and maintainability
- Example endpoints for quiz and question management

## Troubleshooting
- Ensure all services are running and registered in Eureka before making requests through the gateway.
- Use the provided `application.properties` files for correct port and service configuration.
- Check logs for detailed error messages if routing or service calls fail.

## License
This project is for educational purposes.
