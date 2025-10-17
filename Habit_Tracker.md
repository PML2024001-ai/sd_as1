Habit Tracker Web App – Requirements Document
1. Introduction

This document outlines the functional and non-functional requirements for the Habit Tracker Web Application, which helps users build and maintain healthy habits through consistent tracking and visual progress monitoring.

2. Features
2.1 User Authentication

Users must register and log in to access their data.

Passwords must be securely encrypted.

2.2 Habit Management

Users can create, update, delete, and archive habits.

Habits can be set to recur daily, weekly, or on custom schedules.

Users can set reminders and habit goals (e.g., "Drink water 3 times per day").

2.3 Progress Tracking

Track completion of habits with check-ins or streaks.

Display progress via streak counters, calendars, or graphs.

Automatically reset habits based on schedule (e.g., daily reset at midnight).

2.4 Dashboard

Show an overview of today's habits, streaks, and completion rate.

Allow filtering by habit category, frequency, or completion status.

2.5 Notifications (Optional/Stretch Feature)

Send reminders via email or in-app notifications.

3. Non-Functional Requirements

Responsive design for desktop and mobile.

Fast load time (<2 seconds).

Secure API using HTTPS.

Scalable architecture to support growing user base.

4. Tech Stack

Frontend: React.js

Backend: Node.js, Express

Database: MongoDB

5. Assumptions

Users have internet access.

The app does not need offline support.

Users are responsible for checking in habits daily or as per their own schedule.
