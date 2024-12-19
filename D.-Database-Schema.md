## Table of Contents

- [Overview](https://github.com/cecairns/JourneyPro/wiki/A.-Overview)
- [Architecture](https://github.com/cecairns/JourneyPro/wiki/B.-Architecture)
- [UX Flow](https://github.com/cecairns/JourneyPro/wiki/C.-UX-Flow)
- [Database Schema](https://github.com/cecairns/JourneyPro/wiki/D.-Database-Schema)
- [Metrics](https://github.com/cecairns/JourneyPro/wiki/E.-Metrics)
- [API Documentation](https://github.com/cecairns/JourneyPro/wiki/F.-API-Documentation)
- [Backend Services](https://github.com/cecairns/JourneyPro/wiki/G.-Backend-Services)

## Database Schema

## Purpose:
The **JourneyPro** app utilizes Firebase Firestore as its NoSQL database solution to store and manage user data, trip details, activities, expenses, and other app-related information. Firestore's flexible, scalable structure allows for real-time syncing, which is critical for collaborative features like group trip management and expense tracking. This section provides a detailed overview of the structure of the Firestore database, including collections, documents, fields, and data types.

---

## Database Diagram:
![Database Schema Diagram](https://github.com/cecairns/JourneyPro/blob/main/src/Wiki/DatabaseDiagram.png)

---

## Collections and Documents:

**1. Users Collection**
- **Description**: Stores information about each user in the app.
- **Document Structure**: Each document represents a user, identified by their unique `uid`.
  
**Sample Document Fields**:
- `uid` (string): Unique identifier for the user.
- `email` (string): User’s email address.
- `display_name` (string): Display name of the user.
- `photo_url` (string): URL to the user's profile photo.
- `created_time` (timestamp): The time when the user was created.
- `bio` (string): Optional bio for the user.
- `NPS` (string): Net Promoter Score value (optional, for feedback).

**2. Trips Collection**
- **Description**: Stores information about trips created by users.
- **Document Structure**: Each document represents a trip, identified by a unique trip ID.
  
**Sample Document Fields**:
- `startDate` (timestamp): Start date of the trip.
- `endDate` (timestamp): End date of the trip.
- `address` (string): The trip’s destination address.
- `notes` (string): Optional notes about the trip.
- `longlat` (array): Geographical coordinates (latitude and longitude) of the destination.
- `user` (reference): Reference to the user who created the trip.
- `otherUsers` (array): List of other users involved in the trip (can reference users by their email).
  
**Subcollections**:
- **Activities**: Stores a list of activities for each trip.
  - **Fields**:
    - `category` (string): Activity category (e.g., Sightseeing).
    - `address` (string): Address where the activity takes place.
    - `date` (timestamp): Date of the activity.
    - `desc` (string): Description of the activity.
    - `placeName` (string): Name of the activity or location (e.g., Eiffel Tower).
  
- **Expenses**: Stores a list of expenses for each trip.
  - **Fields**:
    - `cost` (number): The amount spent.
    - `currency` (string): Currency used (e.g., USD).
    - `desc` (string): Description of the expense.
    - `name` (string): Name of the person who paid the expense.
    - `owesMoney` (array): List of users who owe money for the expense.
    - `receipts` (string): URL to an uploaded receipt image or file.

---

## Fields and Data Types:

**Users Collection**:
- `uid`: string
- `email`: string
- `display_name`: string
- `photo_url`: string
- `created_time`: timestamp
- `bio`: string
- `NPS`: string (optional)

**Trips Collection**:
- `startDate`: timestamp
- `endDate`: timestamp
- `address`: string
- `notes`: string
- `longlat`: array (latitude, longitude)
- `user`: reference (to the User document)
- `otherUsers`: array (of email addresses or references to other User documents)

**Activities Subcollection**:
- `category`: string
- `address`: string
- `date`: timestamp
- `desc`: string
- `placeName`: string

**Expenses Subcollection**:
- `cost`: number
- `currency`: string
- `desc`: string
- `name`: string
- `owesMoney`: array (of email addresses or references to other User documents)
- `receipts`: string (URL)

---

## JSON Schema:

The following JSON schema provides the structure for how data is stored and validated in the app's Firestore database, following the **305Soft** standard JSON schema format:

**User Document Schema:**
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "uid": {
      "description": "The unique identifier for the user",
      "type": "string"
    },
    "email": {
      "description": "The email address of the user",
      "type": "string",
      "format": "email"
    },
    "display_name": {
      "description": "The display name of the user",
      "type": "string"
    },
    "photo_url": {
      "description": "The URL to the user's profile photo",
      "type": "string",
      "format": "uri"
    },
    "created_time": {
      "description": "The timestamp when the user was created",
      "type": "string",
      "format": "date-time"
    },
    "bio": {
      "description": "Optional bio of the user",
      "type": "string"
    },
    "NPS": {
      "description": "Net Promoter Score for the user",
      "type": "string"
    }
  },
  "required": ["uid", "email", "display_name"]
}

```

**Trip Document Schema:**
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "Trip",
  "description": "Schema for trip documents in Firestore",
  "type": "object",
  "properties": {
    "address": {
      "description": "The address of the trip location",
      "type": "string"
    },
    "city": {
      "description": "The city of the trip location",
      "type": "string"
    },
    "country": {
      "description": "The country code of the trip location",
      "type": "string"
    },
    "dateStart": {
      "description": "The start date of the trip",
      "type": "string",
      "format": "date"
    },
    "dateEnd": {
      "description": "The end date of the trip",
      "type": "string",
      "format": "date"
    },
    "longlat": {
      "description": "The geographic coordinates of the trip location",
      "type": "array",
      "items": {
        "type": "number"
      }
    },
    "notes": {
      "description": "Notes about the trip",
      "type": "string"
    },
    "otherUsers": {
      "description": "List of other users participating in the trip",
      "type": "array",
      "items": {
        "type": "string"
      }
    },
    "activities": {
      "description": "A collection of activities for the trip",
      "type": "object",
      "properties": {
        "Category": { "type": "string" },
        "address": { "type": "string" },
        "date": { "type": "string", "format": "date-time" },
        "desc": { "type": "string" },
        "placeName": { "type": "string" }
      }
    },
    "expenses": {
      "description": "A collection of expenses for the trip",
      "type": "object",
      "properties": {
        "cost": { "type": "number" },
        "currency": { "type": "string" },
        "desc": { "type": "string" },
        "name": { "type": "string" },
        "owesMoney": {
          "type": "array",
          "items": { "type": "string" }
        },
        "receipts": { "type": "string", "format": "uri" }
      }
    }
  },
  "required": ["address", "city", "country", "dateStart", "longlat", "user"]
}

```
