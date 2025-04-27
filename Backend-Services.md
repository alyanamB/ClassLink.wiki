# Backend Services

## Purpose
Detail the configuration and usage of various backend services integrated into the ClassLink application, including authentication, database security, analytics, remote configuration, and A/B testing strategies.

---

## Authentication

**Overview:**  
Authentication is handled using Firebase Authentication. It provides secure access control for users, enabling login, registration, and session management.

**Methods Used:**
- Email and password authentication via Firebase Auth

---

## Cloud Functions

**Overview:**  
_No custom cloud functions are currently in use._

---

## Database Security

**Overview:**  
Firestore security rules are enforced to protect user data integrity and privacy.

**Current Rules:**

* Authentication Required: All read and write operations are restricted to authenticated users.

* Data Ownership Enforcement: Users can only read or write documents they own (e.g., personal profile, their posted study sessions).

* Role-based Access (Planned):
Future updates may implement tutor/admin-specific rules to grant enhanced permissions based on user roles (e.g., verified tutors managing sessions).

---

## Metrics & Analytics

**Overview:**  
Firebase Analytics is used to track user interactions and engagement across the ClassLink app.

**Tracked Events:**
* signup CTR
* User recommendation ratings
* Daily active users
* Retention
* study sessions CTR
* attend study sessions CTR
* withdraw in study sessions CTR
* create study sessions CTR
* study sessions attending CTR

**Purpose of Metrics:**
* Measure user engagement and feature adoption
* Identify areas for feature improvements
* Support data-driven decisions (e.g., evaluating A/B tests)


---

## A/B Testing

**Overview:**  
An A/B test has been set up using Firebase Remote Config to evaluate the impact of showing or hiding the attendee section in a study session. The test focuses on a boolean parameter called attendeeSection, which controls the visibility of a specific UI component—attendeeContainer. This parameter is set to true by default, meaning the attendee section is visible to users unless explicitly changed via Remote Config.
The goal of this A/B test is to determine whether displaying the list of attendees affects user engagement or session participation. By toggling the attendeeSection parameter remotely, we can test different user experiences without needing to redeploy the app. The metric used to evaluate the outcome may include user retention, time spent in the session, or interactions per session, depending on what Firebase Analytics is tracking in conjunction with this configuration.

The goal of this A/B test is to determine whether displaying the list of attendees affects user engagement or session participation. By toggling the attendeeSection parameter remotely, we can test different user experiences without needing to redeploy the app. The metric used to evaluate the outcome may include user retention, time spent in the session, or interactions per session, depending on what Firebase Analytics is tracking in conjunction with this configuration.



**Current Test:**
- **Attendees Section Visibility A/B Test**  
  Tests whether hiding or showing the attendee list on study session cards affects engagement rates.

**Evaluation:**
- Metric: Percentage of users who click into study session details  
- Split groups determined using Remote Config parameters

---

## Remote Configuration

**Overview:**  
Remote Config is used to dynamically update app behavior without requiring code redeployment.

**Example Parameter:**
- `attendeesSection` (Boolean)  
  Controls visibility of the attendee list on session cards. Used in the current A/B test.

---

## Additional Services

**Firebase Messaging:**  
Currently not in use but may be considered for future push notifications.
