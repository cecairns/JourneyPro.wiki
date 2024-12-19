## Table of Contents

- [Overview](https://github.com/cecairns/JourneyPro/wiki/A.-Overview)
- [Architecture](https://github.com/cecairns/JourneyPro/wiki/B.-Architecture)
- [UX Flow](https://github.com/cecairns/JourneyPro/wiki/C.-UX-Flow)
- [Database Schema](https://github.com/cecairns/JourneyPro/wiki/D.-Database-Schema)
- [Metrics](https://github.com/cecairns/JourneyPro/wiki/E.-Metrics)
- [API Documentation](https://github.com/cecairns/JourneyPro/wiki/F.-API-Documentation)
- [Backend Services](https://github.com/cecairns/JourneyPro/wiki/G.-Backend-Services)

## Purpose
The purpose of the JourneyPro app is to provide a comprehensive, user-friendly platform for travelers to plan, organize, and share their trips. It allows individuals and groups to easily manage travel details, including trip planning, activity scheduling, expense tracking, and currency conversion. The app's architecture is designed to be flexible, scalable, and efficient, offering a seamless experience across the frontend and backend, while integrating essential third-party services for enhanced functionality.

## Architecture Diagram
- **Signup/Login Page:**

![Picture of the front and backend architecture of the login and signup pages](https://github.com/cecairns/JourneyPro/blob/main/src/LoginSignupArchitecture.png)

- **Home Page:**

![Picture of the front and backend architecture of the home page](https://github.com/cecairns/JourneyPro/blob/main/src/Wiki/Homepage.png)

## Frontend Architecture
The frontend of the JourneyPro app is built with Flutter/Dart and designed using FlutterFlow for rapid prototyping. The architecture is based on a clean architecture pattern, separating business logic from UI code for better maintainability. Key components include:

- **UI Layer:** Built using FlutterFlow and Flutter, with dynamic pages for trip details, activity management, and expense tracking.
- **Authentication:** Integrates Firebase Authentication for secure user login and registration.
- **Data Fetching:** Utilizes Firebase Firestore to retrieve and display data related to trips, activities, and expenses in real time.
- **UI Components:** Designed for Android with responsiveness, smooth transitions, and dynamic content updates.

## Backend Architecture
The JourneyPro app's backend is powered by Firebase, offering a serverless and scalable solution for handling business logic, data storage, and authentication. Key components include:

- **Firebase Firestore (Database):** A NoSQL, document-oriented database used to store user data, trip information, activities, expenses, and more. The data is structured in collections (e.g., users, trips, activities, expenses).
- **Firebase Authentication:** Manages user sign-up, sign-in, and authentication securely with support for email/password login, Google, Facebook, and other sign-in methods.
- **Firebase Cloud Functions:** Handles server-side logic, such as processing payments, sending notifications, and performing complex operations like creating or editing trip details.
- **Firebase Storage:** Used for storing images (e.g., trip photos, receipts) securely.
- **Third-Party APIs:** Integrated for additional functionality such as currency conversion, location-based services, and activity recommendations.