Welcome to the JourneyPro Developer Documentation!This Wiki contains all the resources, guidelines, and references needed to contribute to the project effectively.

Table of Contents

[Introduction](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#introduction)
[Project Setup](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#project-setup)
[Architecture Overview](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#architecture-overview)
[Development Guidelines](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#development-guidelines)
[API Documentation](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#api-documentation)
[Frontend Development](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#frontend-development)
[Backend Development](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#backend-development)
[Database Schema](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#database-schema)
[Testing and Debugging](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#testing-and-debugging)
[Deployment Guide](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#deployment-guide)
[Contributing](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#contributing)
[FAQs](https://github.com/cecairns/JourneyPro/wiki/Home/_edit#faqs)


***


# Introduction

The Journey App is designed to help users plan, document, and reflect on their travel experiences. The app includes features such as:

- Trip creation and management
- Location-based tagging
- User feedback (e.g., NPS surveys)
- Integration with Google Maps API
- Multi-environment deployment (development, staging, production)


***


# Project Setup

## Prerequisites
- FlutterFlow for UI design 
- Visual Studio Code for custom code 
- Android Studio for testing on Android devices

## Installation
1. Clone the repository:
`git clone https://github.com/your-org/journey-app.git`

2. Navigate to the project directory:
`cd journey-app`

3. Install dependencies:
npm install


***


# Architecture Overview

## High-Level Design
The Journey App follows a three-tier architecture:

Frontend: Built using FlutterFlow for mobile app interfaces.
Backend: Node.js server with RESTful APIs.
Database: MySQL for storing user data, trip details, and survey responses.
Folder Structure
journey-app/
├── frontend/      # FlutterFlow source files
├── backend/       # Node.js API server
├── database/      # SQL scripts for schema and migrations
├── docker/        # Docker configurations
├── tests/         # Unit and integration tests
└── docs/          # Developer documentation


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
 Body:
 {
   "name": "Trip to Paris",
   "startDate": "2024-12-15",
   "endDate": "2024-12-20"
 }
 - Response:
 {
   "id": "123",
   "status": "success"
}
For a full list of API endpoints, visit the [API Reference](https://github.com/cecairns/JourneyPro/wiki/Home/API-Reference.md).


***


# Frontend Development

- FlutterFlow project files are stored in the `frontend/` directory.
- Follow the design principles outlined in the [UI Style Guide](https://github.com/cecairns/JourneyPro/wiki/Home/UI-Style-Guide.md).
- Key screens include:
> Home Page: Displays completed trips and survey links.
> Add New Trip Page: Includes trip creation and conditional NPS surveys.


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