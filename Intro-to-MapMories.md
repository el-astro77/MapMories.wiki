
# MapMories

## Table of Contents
1. [Project Overview](#project-overview)
2. [Key Features](#key-features)
3. [Objective](#objective)
4. [Scope of Work](#scope-of-work)
5. [Technologies Used](#technologies-used)
6. [Conclusion](#conclusion)

## Project Overview

**MapMories** is a web-based application designed to create an interactive travel memory map using advanced technologies to visually map a user's travel history. The application fetches users' travel-related images from their Facebook accounts, analyzes the images to detect recognizable landmarks and locations using the Google Vision API, and plots them on a world map. The app offers a visual and interactive way for users to relive their travel memories and explore past adventures.

## Key Features

### Interactive Travel Memory Map
- Automatically fetches travel-related images from Facebook
- Uses Google Vision API to detect and tag locations and landmarks in the images
- Displays the locations on an interactive world map, allowing users to visually track where they have been

### Relive Travel Memories
- Users can click on pinned locations on the map to view a slideshow of images from that location
- Each location provides relevant information about landmarks, historical facts, or fun trivia
- Creates a personal travel timeline, showcasing trips in a visually appealing manner

## Objective

To provide a Visual Travel Experience by creating an interactive travel journal, allowing users to relive their travel adventures.

## Scope of Work

### Data Integration
- Integrate with Facebook's API to fetch user photos and related metadata
- Use the Google Vision API to recognize landmarks, locations, and objects within photos

### User Interface & Experience
- Develop a visually engaging, user-friendly interface for browsing and interacting with the travel map
- Enable seamless navigation across the world map with clickable photo markers
- Create an integrated photo gallery/slideshow for users to relive memories associated with each destination
- Below is an example UI design of our dashboard, where upon clicking the card, the Facebook post image from which the location, description data is obtained will be displayed

![image](https://github.com/user-attachments/assets/d123283c-c009-4016-8b67-0e57af9e09b0)


### Analytics
- Integrate Google Analytics to track:
  - User interactions
  - Page views
  - Map engagement metrics
- Provide insights into:
  - Popular locations
  - User activity
  - App revisit frequency

## Technologies Used

### Front-End
- React.js
- Mapbox or Google Maps API for interactive world map display

### Back-End
- Node.js with Express.js for server-side logic
- MongoDB for storing user data, travel history, and location data
- Facebook Graph API for accessing user photos
- Google Vision API for location detection and image processing

### Cloud & Storage
- AWS or Google Cloud for image storage and processing
- Firebase or AWS Cognito for user authentication and real-time updates

### Analytics
- Google Analytics for tracking user interactions and app usage


## Conclusion

**MapMories** has the potential to revolutionize how people track, share, and relive their travel experiences. By combining advanced technology with a user-friendly and visually appealing interface, the app not only enriches users' memories but also inspires future travel adventures. It adds value beyond being just a memory-tracking tool, making it an engaging product for travelers worldwide.

---
*Last updated: October 21, 2024*