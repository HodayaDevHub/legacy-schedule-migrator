# Legacy Schedule Migrator

A full-stack application designed to modernize educational administration by automating the transition from legacy spreadsheet systems into a centralized, dynamic database. The platform facilitates the generation of structured weekly schedules, providing customized views for both faculty and students.

## Project Overview

Educational institutions often rely on manual, error-prone processes using spreadsheet software to manage academic timetables. This system serves as a digital transformation tool that parses raw data, resolves scheduling conflicts, and provides a streamlined interface for real-time schedule management.

## Technical Architecture

*   Frontend: React.js, Vite
*   Backend: Node.js, Express.js
*   Database: MongoDB, Mongoose
*   Security: JWT (JSON Web Tokens) for role-based access control

## Key Functionalities

*   Data Migration: Automated processing of legacy scheduling files into a relational NoSQL structure.
*   Conflict Management: Intelligent validation logic to prevent double-booking of instructors, classrooms, or courses.
*   Dynamic Scheduling: Weekly timetable generation with integrated search and filtering capabilities.
*   Role-Based Dashboards: Differentiated interfaces for administrative management, faculty assignment, and student viewing.

## Installation and Setup

### Prerequisites
*   Node.js installed
*   MongoDB instance

### Execution Steps
1. Clone the repository:
   git clone https://github.com/HodayaDevHub/legacy-schedule-migrator.git
   cd legacy-schedule-migrator

2. Configure Environment:
   Navigate to the server directory and create a .env file with the following keys:
   PORT
   MONGO_URI
   JWT_SECRET

3. Initialize Services:
   - Install dependencies in both the server and client directories (npm install).
   - Start the backend server (npm start).
   - Launch the frontend development environment (npm run dev).

## Author

Hodaya
Full Stack Software Engineering Student
