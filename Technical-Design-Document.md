# Technical Design Document

Technical Design Document is divided into the following sections:

* [Big Tasks to Accomplish](#the-big-tasks-to-accomplish)
* [Types of Technologies Needed](#types-of-technologies-needed)
* [High-level Architecture of the Application](#high-level-architecture-of-the-application)
* [Ambiguous Areas Open to Interpretation](#ambiguous-areas-that-might-be-open-to-interpretation)
* [Open questions to be Answered Later](#open-questions-to-be-answered-later)

## The big tasks to accomplish
1. Create a database modal that works for the book library scenario

2. Create proper and efficient queries for backend and database interaction

3. Configure REST API with Flask and design elegant REST API endpoints

4. Configure Flask to handle concurrent requests

5. Design the authentication logic for users to login

## Types of technologies needed:
1. PostgreSQL

2. Flask + uWSGI

3. Heroku

4. JSON

## High-level architecture of the application:
To be determined

## Ambiguous areas that might be open to interpretation:
1. How many people will be using this service?

## Open questions to be answered later:
1. Is it necessary to dockerize the database and backend for automatic deployment?
