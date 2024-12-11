# Database Schema

## Purpose:
The **JourneyPro** app utilizes Firebase Firestore as its NoSQL database solution to store and manage user data, trip details, activities, expenses, and other app-related information. Firestore's flexible, scalable structure allows for real-time syncing, which is critical for collaborative features like group trip management and expense tracking. This section provides a detailed overview of the structure of the Firestore database, including collections, documents, fields, and data types.

---

## Database Diagram:
*A visual representation of the collections and documents in your Firestore database will help convey the structure clearly. You can use diagramming tools like Lucidchart, Draw.io, or Figma to create this diagram.*

- **Users Collection**: Stores individual user data, including profile information.
- **Trips Collection**: Stores trip-specific data, including trip details, dates, activities, and expenses.
- **Activities Subcollection**: Inside each trip document, stores activity details like name, date, and description.
- **Expenses Subcollection**: Inside each trip document, stores expense data like amount, description, and receipts.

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
- `startDat
