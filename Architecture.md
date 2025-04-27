# Architecture

## Purpose
The purpose of this architecture documentation is to provide a comprehensive overview of the ClassLink system design. ClassLink is a university-exclusive academic networking app that connects students with study sessions, tutors, and course-specific forums. 

This document explains how the frontend and backend components interact, including data management, authentication flows, and third-party services. It serves as a foundational reference for developers, contributors, and future expansion efforts.


---

## Architecture Diagram

**Overview:** 

<img src="https://github.com/alyanamB/ClassLink/blob/main/assets/images/AchitectureDiagram.png" alt="Architecture Diagram" width="500"/>
 
_Current high-level system flow:_  
- **Frontend:** FlutterFlow-generated Flutter app
- **Backend:** Firebase services (Firestore, Authentication, Storage)
- **Third-party integration:** Stripe (for tutor payments, planned)

---

## Frontend Architecture

**Overview:**  
The frontend of ClassLink is developed using **FlutterFlow**, a visual development platform that exports Flutter code, enabling rapid UI design and iteration. The user interface is modular, with screens organized around core user flows such as tutor discovery, study session creation, and course-specific forum participation.

**Key Components:**
- Modular page design with reusable custom components (e.g., study session cards, tutor profiles)
- State management using local, global, and Firestore-bound variables
- Conditional rendering and visibility based on user role (e.g., tutor, student)
- Authentication flows integrated with Firebase Authentication

**Technologies and Libraries:**
- Dart (underlying Flutter code)
- FlutterFlow Visual Builder
- Firebase Authentication (Flutter SDK)
- Firestore Database (Flutter SDK integration)


---

## Backend Architecture

**Overview:**  
The backend architecture of ClassLink is fully serverless, utilizing Firebase’s cloud services for core functionalities. This setup provides scalability, rapid development, and low-maintenance infrastructure suitable for academic networking applications.

**Key Services:**
- **Firestore:** Document-based NoSQL database used to store user profiles, study sessions, tutor listings, and forum messages
- **Firebase Authentication:** Handles user registration, login, password resets, and session management
- **Firebase Analytics:** Collects user engagement data for measuring feature effectiveness (e.g., study session participation rates)
- **Firebase Storage (planned):** For hosting uploaded files such as profile pictures
- **Remote Config (future addition):** Reserved for future UI experiments or A/B testing

**Third-Party Services:**
- **Stripe (planned):** To facilitate tutor payment transactions and enable earnings for students and alumni offering tutoring services.

