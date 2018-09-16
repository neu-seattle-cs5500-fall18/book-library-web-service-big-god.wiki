## Project Overview
Your team needs to build a web-service that presents an API exposing these features. This does not require building a web interface on top of it; though that should definitely be a possible consumer of your API. To that end, you need to come up with a reasonable set of APIs that a developer can call using HTTP. This API needs to be able to accept and return JSON data for ease of inter-operation with other systems since that is a widely accepted data format these days. In addition it should have proper documentation so that any developer can write an API client or interfaces for this service.
## Table of Contents

## 2. Tasks to Accomplish
1. Create a database model for storage of book metrics
2. Create proper and efficient queries for backend and database interaction

3. Configure REST API with Flask and design elegant REST API endpoints

4. Configure Flask to handle concurrent requests

5. Design the authentication logic for users to login
## 3. Technologies
1. PostgreSQL

2. Flask + uWSGI

3. Heroku

4. JSON
## 4. High-level Architecture
## 5. Ambiguous Areas
1. How many people will be using this service?
## 6. Open Questions
1. Is it necessary to dockerize the database and backend for automatic deployment?