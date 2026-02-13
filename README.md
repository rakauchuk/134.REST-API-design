# 134.REST-API-design

mvn spring-boot:run
Basic Auth: user / password

GET http://localhost:8080/api/v1/users?page=0&size=5 (w/ Basic Auth)

POST http://localhost:8080/api/v1/users w/ body {"username":"john","email":"john@example.com"}

Actuator: http://localhost:8080/actuator/health, http://localhost:8080/actuator/info
