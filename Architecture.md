# Architecture

## Purpose
Provide a comprehensive overview of the system architecture of the ClassLink application, detailing both the frontend and backend components. This section serves as a foundational reference for understanding how various modules and services interconnect within the app’s overall design.

---

## Architecture Diagram

**Overview:**  
A visual representation of the system's architecture, illustrating the interaction between key components such as the frontend interface, backend services, authentication mechanisms, database schema, and third-party integrations.

_Include architecture diagram here:_  
`![Architecture Diagram](../assets/architecture-diagram.png)`  
<!-- Replace with the actual file path of your uploaded image -->

---

## Frontend Architecture

**Overview:**  
The frontend is developed using **FlutterFlow**, a visual development platform that exports Flutter code, allowing rapid UI prototyping and customization. The interface is structured into modular components aligned with distinct user workflows, including tutor discovery, study session creation, and in-app messaging.

**Key Components:**
- Modular page design with reusable custom components
- State management through local, global, and Firestore-bound variables
- Integration with Firebase Authentication for session handling
- Conditional rendering based on user role (e.g., tutor, student)

**Technologies and Libraries:**
- Dart (underlying Flutter logic)
- FlutterFlow UI Builder
- Firebase Authentication and Firestore integrations via Flutter SDKs

---

## Backend Architecture

**Overview:**  
The backend leverages Firebase's suite of cloud services to deliver a scalable, serverless infrastructure. Core functionalities such as authentication, data persistence, analytics, and remote configuration are managed through Firebase. The architecture also allows for extensibility via custom Cloud Functions if required in future iterations.

**Key Services:**
- **Firestore:** Document-based NoSQL database for storing user profiles, study sessions, forum threads, and messages
- **Firebase Authentication:** Manages user sign-up, login, and session persistence
- **Firebase Analytics:** Tracks user behavior for engagement metrics
- **Remote Config:** Enables real-time UI behavior adjustments (e.g., A/B testing visibility)
- **Cloud Functions (reserved):** Not currently implemented but supported for logic-heavy processes such as transactional handling or role-based access control

**Third-Party Services:**
- **Stripe:** Used for managing tutor payments and platform fee deductions
