## Table of Contents

- [Overview](https://github.com/cecairns/JourneyPro/wiki/A.-Overview)
- [Architecture](https://github.com/cecairns/JourneyPro/wiki/B.-Architecture)
- [UX Flow](https://github.com/cecairns/JourneyPro/wiki/C.-UX-Flow)
- [Database Schema](https://github.com/cecairns/JourneyPro/wiki/D.-Database-Schema)
- [Metrics](https://github.com/cecairns/JourneyPro/wiki/E.-Metrics)
- [API Documentation](https://github.com/cecairns/JourneyPro/wiki/F.-API-Documentation)
- [Backend Services](https://github.com/cecairns/JourneyPro/wiki/G.-Backend-Services)

## Purpose
This section details the configuration and usage of various services integrated into the Journey App, including authentication, cloud functions, database security, metrics/analytics, and remote configuration.

---

## Authentication
- **Configuration and Usage**:
    - **Authentication Method**: The Journey App uses **Firebase Authentication** to manage user logins and sign-ups. It supports multiple authentication methods:
        - **Email/Password**: Users can create an account using their email and a password.
    - **Custom Rules/Integrations**:
        - Upon login, Firebase Authentication generates an **ID token** which is used to authenticate API calls and ensure that the user has access to their data.
        - Firebase Authentication’s **Email Verification** feature is used to ensure users confirm their email addresses before being granted full access.
        - **Custom Claims** are used to grant special privileges to specific users (e.g., admin rights).

---

## Cloud Functions

We did not use any cloud functions in the creation of this application. 

---

## Database Security
- **Security Rules**:
    - Firebase Firestore database security is handled using **Firestore Security Rules**.
    - **Read/Write Rules** are set based on user authentication state and document ownership.
    - For example, users can only access their own data and cannot modify others’ trip information.
    
    Example of Firestore security rules:
```
    service cloud.firestore {
      match /databases/{database}/documents {
        match /users/{userId} {
          // Allow the user to read/write their own data
          allow read, write: if request.auth.uid == userId;
        }
        match /trips/{tripId} {
          // Allow users to read trips they are associated with
          allow read: if request.auth != null && exists(/databases/$(database)/documents/users/$(request.auth.uid));
          // Allow users to create/update their own trip data
          allow write: if request.auth != null && request.resource.data.userId == request.auth.uid;
        }
      }
    }
```

- Rules are set in the Firebase Console under **Firestore Database > Rules**, ensuring secure access to sensitive data while allowing authorized users to interact with the database.

---

### Metrics/Analytics
- **Collection Method**:
    - The Journey App integrates **Firebase Analytics** for tracking key metrics such as:
        - **Daily Active Users (DAU)**: Tracked automatically by Firebase Analytics, based on user sessions and activity.
        - **Retention**: Firebase Analytics also tracks retention data (e.g., 1-day, 7-day, and 30-day retention).
        - **Event Tracking**: Custom events are logged in Firebase Analytics to track specific user actions (e.g., when users start a trip, add a new activity, or check out currency rates).
    
- **Specific Services**:
    - **Firebase Analytics**: Automatically tracks user behavior and provides detailed reports on engagement.
    - **Google Analytics for Firebase**: Provides additional insights into user flows, user demographics, and user interests.

---

## Remote Configuration
- **Usage**:
    - **Firebase Remote Config** is used to control and modify app settings remotely without requiring users to update their app.
    - Remote configurations are applied to **UI features**, **in-app messaging**, and **app behavior**. For example:
        - **Feature Flags**: Toggle specific features (e.g., showing or hiding a new trip feature) depending on the user group or region.
        - **Content Changes**: Dynamically change app content, like currency exchange rates or promotional banners, based on time or region.
    
    Example configuration to toggle a feature:
```json
    {
      "showNewFeature": true
    }
```

- **Updating Components**:
   - When an update is needed, developers can push new configurations through the Firebase Console, and the app will automatically fetch the latest settings on the next app launch or session.

- **Use Case**: Remote configuration is used for A/B testing different features, controlling feature rollouts, or adjusting app settings without requiring a new app release.
