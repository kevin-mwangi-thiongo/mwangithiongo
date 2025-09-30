Project Overview
Part 1 - Laravel Backend

REST APIs:

GET /api/subjects: Lists all subjects with pagination.
GET /api/papers?subject=maths&year=2023: Filters question papers by subject and year.
GET /api/papers/{id}: Returns a paper with nested questions and answers.
POST /api/auth/login: Authenticates users with Sanctum/JWT.


Migrations/Models: Defines subjects, papers, questions, and answers tables and models.
Search and Pagination: Implements query-based search and 10-item pagination.
Rate Limiting: Limits API to 60 requests per minute per user.

Part 2 - Flutter Frontend

Screens:

Login Screen: Authenticates against the Laravel API.
Question Papers List: Fetches and displays papers from /api/papers.
Question Detail Screen: Fetches and shows details from /api/papers/{id} with nested questions/answers.


API Calls: Uses the http package.
Loading Spinner: Displays during data fetching.
Caching: Stores the last viewed paper using SQLite.

Part 3 - Integration and Extras

API Error Handling: Manages network issues and invalid tokens with user feedback.
Search Bar: Added to the Papers List screen to query /api/papers.
Bonus - Offline Access: Supports offline viewing of cached papers using SQLite.

Deliverables

GitHub repository with Laravel backend and Flutter app.

Prerequisites

Laravel Backend:

PHP >= 8.0
Composer
MySQL or SQLite


Flutter Frontend:

Flutter SDK
Dart
Android Emulator/iOS Simulator or Physical Device
