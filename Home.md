# Welcome to the JourneyPro Developer Documentation!

This Wiki contains all the resources, guidelines, and references needed to contribute to the project effectively.

## Table of Contents

1. [Overview](#Overview)  
2. [Project Setup](#project-setup)  
3. [Architecture Overview](#architecture-overview)  
4. [Development Guidelines](#development-guidelines)  
5. [API Documentation](#api-documentation)  
6. [Frontend Development](#frontend-development)  
7. [Backend Development](#backend-development)  
8. [Deployment Guide](#deployment-guide)  
9. [Contributing](#contributing)  
10. [FAQs](#faqs)  

---

## Overview

### Project name:
JourneyPro

### Purpose:
JourneyPro is designed to simplify the trip planning process for individuals and groups. The app allows users to create and manage trips, track expenses, collaborate on activities, and access essential travel tools such as currency converters.

### Brief description:
JourneyPro is a full-stack mobile application built with Flutter/Dart that helps users plan and manage their trips, from budgeting to organizing activities. It supports multiple users, enabling group collaboration on shared trips, and integrates with various external APIs for enhanced functionality.

### Main Features:
- **Trip Planning:** Users can create individual and group trips, set start and end dates, and add destinations.
- **Expense Tracking:** The app allows users to add expenses, track costs, and manage group payments.
- **Activity Management:** Users can suggest, vote on, and add activities to the trip’s itinerary.
- **Currency Converter:** Built-in tool for converting currencies during international travel.
- **Collaborative Features:** Group trip planning with shared access to activities, expenses, and other trip details.

### Technologies Used:
- **Flutter/Dart:** For building the mobile app's user interface and handling frontend logic.
- **FlutterFlow:** Used for rapid prototyping and designing the app’s interface.
- **Firebase:** Provides backend services, including Authentication, Firestore (NoSQL database), and Firebase Cloud Functions for business logic.
- **External APIs:** For currency conversion and other travel-related data.
---

## Project Setup

### Prerequisites

- **FlutterFlow** for UI design  
- **Visual Studio Code** for custom code  
- **Android Studio** for testing on Android devices  

### Installation

1. Clone the repository:  
   ```bash
   git clone https://github.com/your-org/journey-app.git


***


## Architecture Overview

### High-Level Design

The Journey App follows a **three-tier architecture**:

- **Frontend**: Built using FlutterFlow for mobile app interfaces.  
- **Backend**:   
- **Database**: Firestore (NoSQL, document-oriented) for storing user data, trip details, and survey responses.
### Database JSON Schemas

#### User Schema

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "User",
  "description": "Schema for user documents in Firestore",
  "type": "object",
  "properties": {
    "NPS": {
      "description": "Net Promoter Score of the user",
      "type": "string"
    },
    "bio": {
      "description": "The user's biography",
      "type": "string"
    },
    "created_time": {
      "description": "The time when the user was created",
      "type": "string",
      "format": "date-time"
    },
    "display_name": {
      "description": "The display name of the user",
      "type": "string"
    },
    "email": {
      "description": "The email address of the user",
      "type": "string",
      "format": "email"
    },
    "photo_url": {
      "description": "The URL of the user's profile photo",
      "type": "string",
      "format": "uri"
    },
    "uid": {
      "description": "The unique identifier of the user",
      "type": "string"
    }
  },
  "required": ["created_time", "display_name", "email", "uid"]
}
```
#### Trips Schema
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

### Folder Structure

```plaintext
journey-app/
├── frontend/      # FlutterFlow source files
├── backend/       # Node.js API server
├── database/      # SQL scripts for schema and migrations
├── docker/        # Docker configurations
├── tests/         # Unit and integration tests
└── docs/          # Developer documentation
```

***


# Development Guidelines

## Coding Standards 
- Use camelCase for variables and functions, and PascalCase for classes.
- Ensure all work does not have any conflicts with previous work.
- Do frequent pull requests to have the most up to date code. 

## Commit Message Format
Use the following format for commit messages:

[Type] Short description

Details about the change, if necessary.


***


# API Documentation

## Endpoints
1. Create Trip
 - Method: POST
 - URL: `/api/trips`
 - Body:
``` 
 {
   "name": "Trip to Paris",
   "startDate": "2024-12-15",
   "endDate": "2024-12-20"
 }
```
 - Response:
```
{
   "id": "123",
   "status": "success"
}
```
For a full list of API endpoints, visit the [API Reference](https://github.com/cecairns/JourneyPro/wiki/Home/API-Reference.md).


***


# Frontend Development

- FlutterFlow project files are stored in the `frontend/` directory.
- Follow the design principles outlined in the [UI Style Guide](https://github.com/cecairns/JourneyPro/wiki/Home/UI-Style-Guide.md).
- Key screens include:
//edit here Home Page: Displays completed trips and survey links.
Add New Trip Page: Includes trip creation and conditional NPS surveys.


***


# Backend Development
The backend is responsible for managing user data, trips, activities, and expenses. It integrates with Firebase for real-time database and storage management.

## Key Modules
1. Auth
- Manages user authentication using Firebase Authentication.
- Handles user sign-up, login, and session management.
2. Users
- Stores user profile information in the `users` collection.
- Fields include:
> email: User's email address (String)
> display_name: User's full name or display name (String)
> photo_url: Profile picture path (Image Path)
> uid: Unique user identifier (String)
> created_time: Date and time the user account was created (DateTime)
> phone_number: User's phone number (String)
> NPS: Net Promoter Score, used for user feedback (String)
> bio: Short biography of the user (String)
> location: Latitude and longitude of the user's location (Lat Lng)
> Birthday: User's date of birth (DateTime)
3. Trips
Handles trip creation, updates, and deletion.
Stores trip-related information in the trips collection.
4. Activities
Tracks activities associated with trips.
Includes activity details such as name, description, and timestamps.
5. Expenses
Manages expense tracking for trips.
Allows users to log costs associated with travel.

## Deployment Guide

Environment Variables: Set up .env files for each environment:
development.env
staging.env
production.env
Docker Deployment:
Build and run:
docker-compose up --build


***


# Contributing

We welcome contributions! Follow these steps:

1. Fork the repository.
2. Create a feature branch:
git checkout -b feature/my-feature
3. Submit a pull request.
4. Refer to the [Contribution Guidelines](https://github.com/cecairns/JourneyPro/wiki/Home/CONTRIBUTING.md) for detailed instructions.


***


# FAQs

## How do I update the Google Maps API key?
Update the GOOGLE_MAPS_API_KEY environment variable in the .env file.

## Why does the NPS survey not show on the Home Page?
Ensure the user has completed a trip. Surveys are triggered conditionally based on app logic.

This documentation is a living document. Feel free to contribute improvements via pull requests! 