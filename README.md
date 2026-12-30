
# UniTrade – Campus Marketplace

UniTrade is a web-based campus marketplace designed to help college students buy, sell, and reserve second-hand items within their college community. It provides a simple and user-friendly platform for trading books, electronics, stationery, and other useful products.

## Objectives

- Provide a dedicated marketplace for college students.
- Make buying and selling second-hand items easier.
- Promote affordability, sustainability, and reuse.
- Reduce unnecessary expenditure on college essentials.
- Implement a real-world full-stack web application.

## Features

- **Item Listing:** Students can publish items with product details and prices.
- **Browse Items:** Users can view available products on the homepage.
- **Search and Filter:** Users can easily find products based on their requirements.
- **Item Reservation:** Buyers can reserve available products.
- **Database Management:** Product information is stored in MongoDB.
- **Responsive Interface:** Clean and user-friendly design with a Warm Coral theme.
- **Dynamic Updates:** Product listings are updated through backend API operations.

## Technologies Used
[![My Skills](https://skillicons.dev/icons?i=js,html,css,nodejs,express,mongodb)](https://skillicons.dev)


### Frontend
- HTML5 
- CSS3
- JavaScript

### Backend
- Node.js
- Express.js

### Database
- MongoDB
- Mongoose

## Development Tools
[![My Skills](https://skillicons.dev/icons?i=vscode,mongodb,git,github,npm)](https://skillicons.dev)


- Visual Studio Code
- MongoDB Compass
- Git and GitHub
- npm

## Prerequisites

Make sure the following software is installed:

- Node.js
- npm
- MongoDB Community Server
- MongoDB Compass (optional)
- Git

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
```

### 2. Open the Project Folder

```bash
cd UniTrade
```

### 3. Install Dependencies

```bash
npm install
```

### 4. Configure Environment Variables

Create a `.env` file in the root directory:

```env
MONGO_URI=mongodb://127.0.0.1:27017/unitrade
PORT=3000
```

### 5. Start MongoDB

Ensure that the local MongoDB service is running.

### 6. Start the Server

```bash
node server.js
```

### 7. Open the Application

Open the following URL in your browser:

```text
http://localhost:3000
```

## Working of the Application

1. The user opens the UniTrade homepage.
2. The frontend sends a request to the Express.js backend.
3. The backend retrieves available items from MongoDB.
4. The products are displayed on the homepage.
5. Sellers can publish new items using the listing form.
6. Product details are stored in the MongoDB database.
7. Buyers can search, filter, and reserve available items.
8. Reserved items are removed from the available marketplace.

## System Architecture

```text
User
  |
Frontend (HTML, CSS, JavaScript)
  |
REST API
  |
Backend (Node.js, Express.js)
  |
Mongoose
  |
MongoDB Database
```

## Dependencies

- **express:** Handles server-side operations and API routes.
- **mongoose:** Connects the application to MongoDB and manages data.
- **dotenv:** Loads environment variables from the .env file.

## Future Enhancements

- Student authentication and registration.
- College email verification.
- Seller dashboard.
- Email notifications for reserved items.
- Direct communication between buyers and sellers.
- Online payment integration.
- Product ratings and reviews.

## Conclusion

UniTrade demonstrates the practical implementation of full-stack web development by integrating a responsive frontend, an Express.js backend, and a MongoDB database. The project provides a convenient and sustainable solution for trading second-hand products within a college community.

## Author

**Devansh Kumar**

- B.Tech – CSE (Data Science)
- ABES Engineering College, Ghaziabad

## Project Purpose

This project was developed as part of the Full Stack Development academic curriculum.
