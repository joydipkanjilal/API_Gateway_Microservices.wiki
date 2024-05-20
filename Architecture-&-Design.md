# System Architecture
This application leverages an API Gateway to route requests to the appropriate downstream service.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/2af8230d-b2df-42db-9315-eb24d9ffb9d7)

Figure 1: The API Gateway in action!

This example application comprises two modules, namely, Product and Customer. There is also a Gateway module which calls the APIs of each of these modules when needed.

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/961e5da9-e190-46ee-af90-5bb9624db012)

Figure 2: The Customer Module

![image](https://github.com/joydipkanjilal/API_Gateway_Microservices/assets/2444379/5db064b5-e01f-487f-9149-606cba46bd78)

Figure 3: The Product Module
