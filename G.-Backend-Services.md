#### Purpose
This section details the configuration and usage of various services integrated into the Journey App, including authentication, cloud functions, database security, metrics/analytics, and remote configuration.

---

### Authentication
- **Configuration and Usage**:
    - **Authentication Method**: The Journey App uses **Firebase Authentication** to manage user logins and sign-ups. It supports multiple authentication methods:
        - **Email/Password**: Users can create an account using their email and a password.
    - **Custom Rules/Integrations**:
        - Upon login, Firebase Authentication generates an **ID token** which is used to authenticate API calls and ensure that the user has access to their data.
        - Firebase Authentication’s **Email Verification** feature is used to ensure users confirm their email addresses before being granted full access.
        - **Custom Claims** are used to grant special privileges to specific users (e.g., admin rights).

---

### Cloud Functions
- **Overview**:
    - **Firebase Cloud Functions** are used to handle backend operations triggered by specific events, such as creating or updating trip data, sending notifications, or calculating costs for shared trips.
    
- **Triggers**:
    - **HTTP Triggers**: Some cloud functions are invoked via HTTP requests from the app (e.g., for saving trip data, processing user input, etc.).
    - **Firestore Triggers**: Functions can be triggered by changes in Firestore, such as document creation, updates, or deletions. For example, when a user adds a new trip, a function may be called to update other related data (e.g., cost calculation or trip summaries).
    
- **Code**:
    - Firebase Cloud Functions are written in **Node.js** and are deployed using Firebase CLI. Each function is responsible for performing specific operations, such as saving trip details or sending notifications.
    
    Example of a Cloud Function to save trip data:
    ```javascript
    const functions = require('firebase-functions');
    const admin = require('firebase-admin');
    admin.initializeApp();

    exports.saveTripData = functions.https.onRequest((req, res) => {
        const { userId, tripName, startDate, endDate, destination, notes } = req.body;
        return admin.firestore().collection('trips').add({
            userId,
            tripName,
            startDate,
            endDate,
            destination,
            notes,
        }).then(() => {
            res.status(200).send({ status: 'success', message: 'Trip data saved successfully' });
        }).catch((error) => {
            res.status(500).send({ status: 'error', message: error.message });
        });
    });
    ```

- **Code Documentation**:
    - All cloud function code is documented within the Firebase project, with clear comments explaining the logic behind each trigger and function. Each function has a description in the code header, as well as parameters and expected outputs.

- **Deployment**:
    - Cloud functions are deployed using Firebase CLI by running `firebase deploy --only functions` in the terminal. This ensures the latest version of the functions is always live.

---

### Database Security
- **Security Rules**:
    - Firebase Firestore database security is handled using **Firestore Security Rules**.
    - **Read/Write Rules** are set based on user authentication state and document ownership.
    - For example, users can only access their own data and cannot modify others’ trip information.
    
    Example of Firestore security rules:
    ```json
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

### Remote Configuration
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
