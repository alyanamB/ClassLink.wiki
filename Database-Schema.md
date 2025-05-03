# Database Schema

## Purpose  
Detail the structure of the Firestore database used in the ClassLink app, including the organization of collections, document fields, and the relationships between them.

---

## Database Diagram

**Overview:**  
A visual representation of the Firestore database, showing the collections, subcollections, and their relationships.

_Include database schema diagram here:_  
`![Database Diagram](../assets/database-diagram.png)`  
<!-- Replace with actual path once image is uploaded -->

---

## Collections and Documents

**Overview:**  
Each top-level collection in Firestore, including their purpose and the general structure of their documents.

**Key Collections:**

- users : Main collection to store all important user information with each document holding information for each user.  
- tutors : Collection of all users who's "tutor_interest" variable is set to true. Each document contains important information regarding tutor accounts including their availability and the courses they are tutoring for. 
- study_sessions : collection of the study sessions with each document containing the details of that specific study session. 
- nps_response : collection of responses to the NPS Survey with each document containing the rating given by the user.
- majors : collection with each document representing a specific academic major. 
- chats : collection of the different chats with each document containing important information about the chat including the last message sent, the users in that chat, and the Date/Time the chat was created.  
- forumns : collection of the different forums with each document containing important information about that specific forum including a user count, the last message sent, and when the forum was created. 
- chat_messages : collection of the individual chat messages sent with the documents including the message itself, the sender, and the chat reference. 
- forumns_chat : collection of the individual messages sent in the forums with the documents including the message itself, the sender, and the message reference. 

---

## Fields and Data Types

**Overview:**  
Details the fields used within each document, their data types, and any relationships or nested structures that exist between documents or collections.

**Example of the "users" Field Structure:**

- academic_status
"Undergraduate"
(string)


- created_time
April 30, 2025 at 12:49:13 PM UTC-4
(timestamp)


- display_name
"testing 16"
(string)


- email
"testing16@uri.edu"
(string)


- major
"Computer Science"
(string)


- photo_url
""
(string)


- tutor_interest
false
(boolean)


uid
"9LSNzTcY7xhuYA74omGvkSQcLb42"


---

## JSON Schema

**Overview:**  
Standardized JSON representation of document structures based on the 305Soft format. This provides a consistent way to understand and validate data models across the app.

```json
{
  "example_field": "value",
  "another_field": 123,
  "nested_object": {
    "sub_field": true
  }
}
