## Table of Contents
* [Big Tasks to Accomplish](#big-tasks-to-accomplish)
* [Technologies](#technologies)
* [High-level Architecture](#high-level-architecture)
* [Ambiguous Areas](#ambiguous-areas)
* [Open Questions](#open-questions)
## Big Tasks to Accomplish
1. Database

Design a database model for storage of book metrics. Create tables in PostgreSQL.

2. API Endpoints

Design elegant RESTful API endpoints to retrieve information from database. Complete API documentation. Configure RESTful API with Flask.

3. Back-End

Create proper and efficient queries for backend and database interaction.

4. UI

Design a user interface that is friendly to new users and is easy to use. May consider polish the front-end as we're finishing the project.

5. Deploy

Deploy the web service application to Heroku. 

6. *Concurrent Requests

To scale up the system.

7. *Login Authentication

## Technologies

Python

Flask (simple web framework) + uWSGI

PostgreSQL (for data storage)

Heroku (for deployments)

GitHub (for source control)

Swagger (for API documentation)

JSON (for API interoperability)

## High-level Architecture
![diagram](https://00e9e64bacf032651473a5d6ada0deac1444dd8e828a9dba2c-apidata.googleusercontent.com/download/storage/v1/b/msd-5500/o/MSD.jpeg?qk=AD5uMEu4bpnUz6IESMHW05FUMRv-W7xkzpcN-DKvk02xfamiF7RCgtKLJ1QfGM88gq5v9dWg-okr1bCuy4RDr_rCPZlpGrAuNDh472uRIq-x2ad5-oYBkCw1S3p0rSUJF8DCJQZJmYY2G_Ur7pjjJ6ItkbPmLrFm0VtsDgrnP5ckqMUYQXQvM3Etrs7fHQjUQSsPLl4hScjq5OGd25-NhJsD0dov7J1KY32a4Ykcw64evJtgw7Fr0MCzgtXu7QYVZCiY15JlqGVHTZAahzB0dAAph7Uu4koyhj1o5ASWvjzXeiO7CrpBu4F6xwic4j8qGq4Qoz-Ntg-UfpTMANbXIWasVeCXivCyqtsaGXMkU6yQd75B8Sx3DgKRkF7Df6-0-_IWzYB8CIfbi6UKgC_GRn8H4NKuf9rOktPxTXFdepyBUHYxABkZTtjZoleYW0a-hBfu_XyGdrCJo5U7EEYCdAB1mjJs4iPZNykjy-KYfowB-pLjwiZ9VwuHCzEs2Q2awFUF1LUShCxpEW52unQTQMqd6W94ghaQEGwoNXL9emylMCDQ3Ejf1g58ipbMpX98OB6jwh1BlUC5GDLBkCcm33B9nHIflHqiRNArTnAcjGQc3R2BqdSfOb80OBmKCUzW1Prn_266i_UCzeufMw35MBm4V2nVGSiuI5EsjdTkfUhzy-o1B83iazG0gVK361mqGk-G49x7wOCryeCpfeRKLXE_2hxT4fFAHRRneaYQohYXVMbBzqh-qIvgDkFbY8gv27CBDUlJb8aw)

## Ambiguous Areas
1. How many people will be using this service?
## Open Questions
1. Is it necessary to dockerize the database and backend for automatic deployment?