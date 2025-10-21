# Section 1: Architecture Summary

This Spring Boot application follows a layered architecture using both MVC and REST principles. It exposes REST APIs for managing entities such as patients, doctors, and appointments. The backend is built using Spring Boot and connects to a MySQL database for storing and retrieving data.

The controller layer handles HTTP requests and delegates the business logic to the service layer. The service layer interacts with the repository layer, which uses Spring Data JPA for CRUD operations. This layered design provides modularity, making the system easier to test, maintain, and extend in the future.






# Section 2: Numbered Flow of Data and Control

1. The user interacts with the application via the frontend or REST API client (for example, to book an appointment or view patient details).  
2. The request is received by the appropriate REST or MVC controller in the Spring Boot application.  
3. The controller validates input and forwards the request to the corresponding service layer.  
4. The service layer applies business rules and interacts with the repository layer to access data.  
5. The repository layer uses Spring Data JPA to perform CRUD operations on the MySQL database.  
6. The retrieved or updated data is passed back through the service layer to the controller.  
7. Finally, the controller sends the response to the client—either as a JSON response for REST APIs or a rendered Thymeleaf page for dashboards.  
