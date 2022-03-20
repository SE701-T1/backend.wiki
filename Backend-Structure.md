# Backend Structure

## General Overview

The backend codebase is a Spring Boot project, with most code split between the general categories of Controllers, Domain Objects, Data Transfer Objects, Repositories, and Services. Some exceptions exist for more specific code which doesn't fit a specific category or sub-team. The contents of each category is further split by sub-team into a sub-category for easier code owner integration. These sub-categories include communication, pairing, timetable, and users. There are also files within the root directory such as `pom.xml` which contains information and configuration details of the project that is used by Maven to build the project. This structure is mirrored in a test directory, which also contains testing resources like SQL scripts. 

## Category Overviews

### Config
The config folder contains files that handle web security, authentication and authorization of the user. This includes the generation of tokens, secret keys, interceptors and configuration. 

### Controllers
The controllers folder contains files that are used to consume Services and define endpoints and methods for the frontend to use. The communication sub-category folder contains files that help with defining communication related endpoints such as getting all users of a chatroom and getting all messages sent to a user. The pairing sub-category folder contains files that help with defining pairing related endpoints such as getting possible buddies for a user. The timetable sub-category folder contains files that help with defining timetable related endpoints such as getting the courses of a user, getting all the users of a course, and getting the uploaded timetable file from the user. The users sub-category folder contains files that help with defining users related endpoints such as getting the user ID, getting the user by id, getting a user logging in with Google, and retrieving and deleting buddies from a user.

### Domain Objects
Domain Objects represent entities in the application such as Users, Buddies, and Courses

### DTOs
Data Transfer Objects generally mirror data fields of a Domain Object and are used to transfer this data to the frontend

### Interceptor
The interceptor folder contains a file that handles the appropriate HTTP requests and responses for the user and to add the user to the request session.

### Repositories
Repositories are generally consumed by Services and handle interactions with the database

### Services
Services contain the main business logic of the application

### Socket
The socket folder contains files that are needed for messaging between users. This folder contains files that help with general chat event handling, creating, sending and reading a message from a user.