# Backend Structure

## General Overview

The backend codebase is a Spring Boot project, with most code split between the general categories of Controllers, Domain Objects, Data Transfer Objects, Repositories, and Services. Some exceptions exist for more specific code which doesn't fit a specific category or subteam. The contents of each category is further split by subteam for easier code owner integration. This structure is mirrored in a test directory, which also contains testing resources like SQL scripts. 

## Category Overviews

### Controllers
Controllers generally consume Services and define endpoints and methods for the frontend to use

### Domain Objects
Domain Objects represent entities in the application such as Users, Buddies, and Courses

### Data Transfer Objects
Data Transfer Objects generally mirror data fields of a Domain Object and are used to transfer this data to the frontend

### Repositories
Repositories are generally consumed by Services and handle interactions with the database

### Services
Services contain the main business logic of the application