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

# FAQs

## How do I update the Google Maps API key?
Update the GOOGLE_MAPS_API_KEY environment variable in the .env file.

## Why does the NPS survey not show on the Home Page?
Ensure the user has completed a trip. Surveys are triggered conditionally based on app logic.

This documentation is a living document. Feel free to contribute improvements via pull requests! 