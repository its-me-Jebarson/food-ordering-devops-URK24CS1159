# Activity 6 – API Gateway and Microservices Best Practices

## What Does an API Gateway Do?
An API Gateway acts as a single entry point between client applications and multiple microservices.

Its main responsibilities are:
- **Centralized entry point:** Gives clients one common address to access backend services.
- **Request routing:** Sends each request to the correct microservice.
- **Authentication:** Can help verify the identity of users.
- **Rate limiting:** Controls the number of requests accepted in a period.
- **Request management:** Can validate requests and combine responses from services.

### Example
When a customer uses the food ordering application:
- Login request → User Service
- Restaurant search → Restaurant Service
- Food selection → Menu Service
- Order placement → Order Service
- Payment → Payment Service

The API Gateway receives each request and routes it to the appropriate service.

## Five Microservices Best Practices
1. **Single responsibility:** Each service should focus on one business responsibility.
2. **Loose coupling:** Services should have limited dependency on the internal details of other services and communicate through defined APIs.
3. **Independent deployment:** A service should be updateable and deployable without redeploying every other service.
4. **Fault isolation:** A failure in one service should be prevented from unnecessarily bringing down the whole application.
5. **Independent scaling:** Scale only the services that need additional capacity.

### Food Ordering Example
During lunch hours, the Order Service may receive more requests. With a microservices design, the Order Service can be scaled separately instead of scaling the entire application.
