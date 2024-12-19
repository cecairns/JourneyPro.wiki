## Table of Contents

- [Overview](https://github.com/cecairns/JourneyPro/wiki/A.-Overview)
- [Architecture](https://github.com/cecairns/JourneyPro/wiki/B.-Architecture)
- [UX Flow](https://github.com/cecairns/JourneyPro/wiki/C.-UX-Flow)
- [Database Schema](https://github.com/cecairns/JourneyPro/wiki/D.-Database-Schema)
- [Metrics](https://github.com/cecairns/JourneyPro/wiki/E.-Metrics)
- [API Documentation](https://github.com/cecairns/JourneyPro/wiki/F.-API-Documentation)
- [Backend Services](https://github.com/cecairns/JourneyPro/wiki/G.-Backend-Services)

#### Purpose
This section documents the Web APIs and custom cloud functions used by the Journey App. It includes details of API endpoints, request methods, data formats, and authentication mechanisms.

---

### API Endpoints

- **Google Maps API**

    - **Purpose**: Provides location-based services such as geocoding, reverse geocoding, and placing markers on maps.
    - **Endpoint**: `https://maps.googleapis.com/maps/api/`
    - **Key Features**:
        - Geocoding
        - Directions and Routes
        - Distance Matrix
        - Places API
        - Static Maps

---

### Request and Response Formats

#### Google Maps API Request and Response Example

- **Geocoding Request**
    - **Request Format**:
      ```plaintext
      https://maps.googleapis.com/maps/api/geocode/json?address=Paris,France&key=YOUR_API_KEY
      ```
    - **Response Format**:
      ```json
      {
          "results": [
              {
                  "geometry": {
                      "location": {
                          "lat": 48.8566,
                          "lng": 2.3522
                      }
                  },
                  "formatted_address": "Paris, France"
              }
          ],
          "status": "OK"
      }
      ```
---

### Authentication

- **API Keys**: For external APIs like Google Maps, API keys are used to authenticate and authorize requests.
    - **Key Management**: The API keys are stored securely in environment variables and are never hard-coded in the app source code.
    - **Firebase Authentication**: For backend communication with Firebase, Firebase Authentication is used to ensure that only authenticated users can access the app's data. Each API call verifies the user's ID token to validate their session.

    **Google Maps API Authentication**:
    - API keys are generated in the Google Cloud Console and associated with the app.
    - These keys are passed as a query parameter (`key=YOUR_API_KEY`) in requests to the Google Maps API.

    **Firebase Authentication**:
    - Used to authenticate users when they log in or sign up via Firebase Authentication (email/password, Google sign-in, etc.).
    - The authentication token is included in headers for API calls to ensure secure communication between the app and Firebase services.
