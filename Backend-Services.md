# Backend Services

## Purpose
Detail the configuration and usage of various services integrated into the app.

---

## Authentication

**Overview:**  
Configuration and usage of authentication methods, including any custom rules or integrations.

**Methods Used:**
- Email and password authentication via Firebase Auth

---

## Cloud Functions

**Overview:**  
_No custom cloud functions are currently in use._

---

## Database Security

**Overview:**  
Describes the rules and restrictions applied to the Firestore database.

- Firestore security rules restrict read/write access to authenticated users
- Role-based access may be added in future iterations for tutors and admins

---

## Metrics & Analytics

**Overview:**  
Details how metrics are collected to monitor user engagement and behavior.

- Metrics are collected using **Firebase Analytics**
- Events tracked include logins, tutor messages, study session joins, and filter usage

---

## A/B Testing

**Overview:**  
Describes active A/B testing setup and evaluation metrics.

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
