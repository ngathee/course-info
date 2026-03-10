# Core Java Project: Course Info 
### *By Sander Mak on PluralSight* 
This is a project to refresh my Java skills. It also touches on other tools in Java echo system
such as: 
- Maven
- SLF4J 
- Jackson
- JAX-RS/Jersey
- H2 Database 
- JUnit 

## Concepts
### Calling External API using CLI Tool
Here, Course Info CLI calls PluralSight course API
- HTTP Call - HttpClient
- Response object - Java Record
- JSON → Object - Jackson Library 
- Testing - JUnit (Unit testing)

### Storing data in database 
Concepts: Refactoring and Modularization 

Parent POM (Common configurations) → Sub-module POMs 

Repository abstraction leads to:
- Clean code
- Tech swapping (Using Repository pattern) 
- Improved testability 
- JDBC relational database interaction

Other skills learned is in memory database H2 Database, JUnit
testing and mocking. 

### REST API
Implement GET request for all courses and POST request for adding 
notes to a course  ID.
Gained skills on:
- JAX-RS API
- JAX-RS Implementation(Jersey)
- Annotation driven development 

### Moving to Production 
Make the application ready for production by refactoring POMs, unifying logging and 
packaging the application into a single runnable JAR file using a 
maven-shade-plugin.

Skills learned:
- Unified logging (Using a bridge library → jul-to-slf4j)
- Externalizing application configuration 
- Maven dependency management 
- Packaging the application by creating a runnable JAR file














