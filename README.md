# EventHorizon
EventHub
A modern event management platform where users can create, discover, and RSVP to local events. Built with React, Express.js, and PostgreSQL.

🌟 Features
User Authentication - Secure login with Replit OAuth
Event Discovery - Browse and search upcoming events
Event Creation - Create and manage your own events
RSVP System - Simple Yes/No/Maybe responses to events
User Dashboard - View your created events and RSVPs
Location-Based - Filter events by city
Responsive Design - Works great on all devices
🚀 Getting Started
Prerequisites
Node.js 20+ installed
PostgreSQL database (automatically provisioned in Replit)
Replit account for authentication
Installation
Clone the repository

git clone <your-repo-url>
cd eventhub
Install dependencies

npm install
Set up the database

npm run db:push
Start the development server

npm run dev
The app will be available at http://localhost:5000

📖 How to Use
For Event Attendees
Browse Events - Visit the homepage to see all upcoming events
Search & Filter - Use the search bar or city filter to find specific events
RSVP to Events - Click on any event's RSVP button and choose Yes/No/Maybe
View Your RSVPs - Check your dashboard to see all events you've responded to
For Event Organizers
Create Events - Click the "Create Event" button on the homepage
Fill Event Details - Add title, description, date, time, city, and category
Manage Events - View all your created events in the dashboard
Track RSVPs - See how many people are attending your events
🏗️ Project Structure
eventhub/
├── client/                 # Frontend React app
│   ├── src/
│   │   ├── components/     # Reusable UI components
│   │   ├── pages/         # Main app pages
│   │   ├── hooks/         # Custom React hooks
│   │   └── lib/           # Utility functions
├── server/                # Backend Express.js app
│   ├── db.ts             # Database connection
│   ├── routes.ts         # API endpoints
│   ├── storage.ts        # Database operations
│   └── replitAuth.ts     # Authentication logic
├── shared/               # Shared types and schemas
│   └── schema.ts         # Database schema and types
└── package.json          # Dependencies and scripts
🗄️ Database Schema
Users Table
id - Unique user identifier
email - User's email address
firstName - User's first name
lastName - User's last name
profileImageUrl - Profile picture URL
Events Table
id - Unique event identifier
title - Event name
description - Event details
date - When the event happens
city - Event location
category - Event type (technology, food-drink, etc.)
createdBy - ID of the user who created it
RSVPs Table
id - Unique RSVP identifier
userId - Who's responding
eventId - Which event they're responding to
status - Their response (yes/no/maybe)
🛠️ API Endpoints
Authentication
GET /api/login - Start login process
GET /api/logout - Logout user
GET /api/auth/user - Get current user info
Events
GET /api/events - Get all events
GET /api/events/:id - Get specific event
POST /api/events - Create new event
PATCH /api/events/:id - Update event
DELETE /api/events/:id - Delete event
RSVPs
POST /api/rsvps - Create or update RSVP
GET /api/rsvps/my - Get user's RSVPs
DELETE /api/rsvps/:eventId - Remove RSVP
🎨 Design System
The app uses a modern design with:

Primary Color: Blue (#0EA5E9)
Typography: Inter font family
Components: shadcn/ui component library
Styling: Tailwind CSS
Icons: Lucide React
📱 Responsive Design
EventHub works perfectly on:

Desktop computers
Tablets
Mobile phones
The layout automatically adjusts to provide the best experience on any screen size.

🔒 Security Features
Secure Authentication - OAuth integration with Replit
Protected Routes - Authentication required for creating events and RSVPs
Input Validation - All forms validate data before submission
SQL Injection Protection - Using Drizzle ORM for safe database queries
🤝 Contributing
Fork the repository
Create a feature branch (git checkout -b feature/amazing-feature)
Make your changes
Commit your changes (git commit -m 'Add amazing feature')
Push to the branch (git push origin feature/amazing-feature)
Open a Pull Request
