# Requirements

## Actors
The system includes three main actors:
- **Manager** — manages dynamic recommendation rules and views rule trigger statistics
- **User** — receives recommendations through REST API and Telegram bot
- **External System** — clears caches and requests service information

## Functional requirements

### FR-1 Static recommendations
**User Story:**  
As a **User**, I want to receive product recommendations based on predefined static recommendation rules so that I can see relevant banking products.

### FR-2 Dynamic recommendations
**User Story:**  
As a **Manager**, I want to create dynamic recommendation rules through REST API so that recommendation logic can be updated without changing application code.

### FR-3 Get recommendations by user ID
**User Story:**  
As a **User**, I want to request recommendations by `user_id` through REST API so that I can receive a personalized list of products.

### FR-4 Get recommendations by username in Telegram bot
**User Story:**  
As a **User**, I want to request recommendations by username through Telegram bot so that I can receive recommendations in chat form.

### FR-5 Delete dynamic rule
**User Story:**  
As a **Manager**, I want to delete a dynamic recommendation rule so that outdated or incorrect rules can be removed.

### FR-6 View dynamic rule statistics
**User Story:**  
As a **Manager**, I want to get dynamic rule trigger statistics so that I can evaluate how often each rule is applied.

### FR-7 Clear caches
**User Story:**  
As an **External System**, I want to clear recommendation caches so that the application reloads fresh data after changes.

### FR-8 Get service info
**User Story:**  
As an **External System**, I want to request service name and version so that I can identify the running application instance.

## Non-functional requirements

### NFR-1 API response time
The recommendation API should return results with acceptable response time for normal requests and should support cache-based optimization.

### NFR-2 Error visibility
Application errors should be visible in logs so that failures can be diagnosed during development and operation.

### NFR-3 Maintainability
The system should separate controllers, services, repositories, and rule logic so that new recommendation rules and endpoints can be added with minimal impact on existing code.

## Use Case Diagram
The use case diagram should include:
- **Manager**
  - Create dynamic rule
  - Delete dynamic rule
  - View rule statistics
- **User**
  - Get recommendations via REST API
  - Get recommendations via Telegram bot
- **External System**
  - Clear caches
  - Get service info
## Use Case Diagram
<img width="590" height="432" alt="image" src="https://github.com/user-attachments/assets/049d48a5-27ff-4459-946e-13977f511658" />
