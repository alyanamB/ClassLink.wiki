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
Descriptions of each top-level collection in Firestore, including their purpose and the general structure of their documents.

**Key Collections:**
- Collection 1: Description
- Collection 2: Description
<!-- Add additional collections as needed -->

---

## Fields and Data Types

**Overview:**  
Details the fields used within each document, their data types, and any relationships or nested structures that exist between documents or collections.

**Example Field Structure:**
- `field_name_1`: `String` – Description
- `field_name_2`: `Timestamp` – Description
- `field_name_3`: `Reference` to `users` – Description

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
