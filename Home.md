# AireBugTracker project documentation

This wiki is concerned with documenting the Aire Logic "Bug tracker" design and user stories.

This project aims to implement a simple bug tracker with user interface and api.

[User Stories](https://github.com/Pat0402/AireBugTracker/wiki/User-Stories) based on the project brief can be found here.

## Running the solution
It is recommended you install Docker Desktop
https://www.docker.com/?utm_source=google&utm_medium=cpc&utm_campaign=search_emea_brand&utm_term=docker_exact&gclid=Cj0KCQjwkOqZBhDNARIsAACsbfKZMlGn5TkfEN0CefPbYjspER2TWQhKFYevGr26R1x_FL1PeJjX8bQaApFAEALw_wcB

Then <br>
 ~~~ 
> CD "path/to/gitrepo"
> docker-compose build
> docker-compose up
~~~

This will spin up 3 containers, the api, web app and sql server.

**api address    :** http://localhost:8000 <br>
**swagger address:** http://localhost:8000/swagger/index.html <br>
**web app address:** http://localhost/8080 <br>
**sql server     :** 127.0.0.1, 8433 <br>
**sql user       :** sa <br>
**sql password   :** DevPassword123

There is config to run on a local machine also but will require sql server, dotnet 6 and ef 6.4. I've only tested this config running through visual studio ide but I'm sure CLI commands will work if you set the env to Development.

## Folder Structure
```
+---AireBugTrackerApi
|   +---Controllers
|   +---Helpers
|   \---Properties
+---AireBugTrackerWeb
|   +---Controllers
|   +---Models
|   +---obj
|   |   +---Container
|   +---Properties
|   +---Views
|   |   +---Bug
|   |   +---Shared
|   |   \---User
|   \---wwwroot
|       +---css
|       +---js
|       \---lib
+---DatabaseContext
|   +---Migrations
|   +---Models
+---Repositories
+---RespositoryTests
|   +---Helpers
+---Services
|   +---Interfaces
|   +---Models
+---ServiceTests
```

## Project Management
I used a Jira project to write barebones user stories and tasks to track progress. Branch naming largely uses the Jira task id as a prefix. 

![image](https://user-images.githubusercontent.com/10773429/193589654-37e69b82-feaa-435e-b257-199a21c42348.png)


# Design/Architecture 

## Overview

My initial plan, given the requirement to produce an API and UI was to produce a dotnet Web API with an SPA front end. After further consideration, I decided writing an SPA was overkill for such a simple application. I ended up with a stand alone HTTP api with Swagger support and a simple MVC app.

The solution implements the "Repository pattern" in a basic 3 tier way, I have split to solution in to 3 reusable projects. This means I could hypothetically switch out the db, repository and service implementation with minimal code changes to the other layers. For a more complex application I would shy away from the repository pattern as it can be fairly restrictive when running multiple queries and joins, especially with highly relational data.

## Layers
1. DataContext project using EF6 and sqlserver - concerned with the db design and migrations
2. Repository project - concerned with accessing and querying the db
3. Service layer - concerned with business logic and calling repository methods.

## Data model
* I took the specification literally so the models are as described, the only assumption I made was that a bugs Title must be unique.
* I considered having multiple components to the name field but decided it was needless for the purposes of this application.
* I also considered making the Users name unique but people can obviously have the same name (in a real application there would be a unique username to identify the person) 
* I opted for auto generated ints for the PK, if this was a real application I would have probably gone with GUID/UUID, ints can become a nightmare if you need to migrate data to other instances or environments.
* The requirements doc only mentioned two states: Open | Closed, I opted for a bool/bit in sql for this. In reality there would probably be more than two and would warrant a varchar with an in code list of states (maybe an enum or string consts) or a lookup table. It would likely need a state change table also e.g. (Opened at this time,  Assigned at this time etc..) 

![image](https://user-images.githubusercontent.com/10773429/193834066-96f734c6-0dec-4521-b3a7-dcfa99a52eae.png)

## CI
There is a basic CI step that builds and runs unit tests using github actions, this triggers on a PR and Merge

## Testing
Primarily unit tests for the service and repository layer methods. The repo layer uses an in memory db and the service layer mocks out the repo methods.
There is no custom javascript code used in the web app so I used manual testing with google chrome for the UI (normally I would test all latest browsers).
It would be nice to add integration testing but I deemed it out of scope for this project given time constraints.

## DB migrations
They can be generated and applied to your local sql server instance with Add-Migration and Update-Database commands. If using docker, currently the latter needs to be run with -script and applied manually through sql server management studio. As there are no migrations to apply, EF will auto create the db on first access from either application.

# Future development and improvements

In an imaginary future I would suggest the following improvements.

### Add HTTPS support for local development
Visual studio does this out of the box but won't work with linux containers (as used here), a simple improvement would be to script a self signed certificate on the two web containers to align with a prod environment.

### Add authentication
I opted against auth simply because there was no explicit requirement. Obviously in a real project both the api and web app would need to be secured. OAuth2 with SSO would make sense for the web app. The API would need an endpoint that generated a token used to call the other API endpoints.

### Integration tests
Unit tests are useful and give a degree of protection against regression issues. It is ideal however, to have proper end to end integration tests. Containers help with this but are not the complete solution, It would be nice to be able to spin up the containers, seed some data and have tests that access the endpoints from the outside while validating the results.

### Load tests
Not much to say here, hammer the endpoints and monitor response times while profiling the database.

### RBAC
Who can create and edit users (anyone right now)? Would need roles and permissions to determine who can do what.

### Monitoring
Real time monitoring would be a must if the app was deployed on the internet. e.g. Is the application up? Are there server or client errors?
If deployed to a cloud provider, you'll likely get this out of the box. If it's on prem, tooling may need to be installed. e.g. Prometheus  

### Filtering, pagination and search
Currently lacking all the standard stuff, there are "filter" methods on the two repository classes. The user one is not implemented, the Bug method filters by "IsOpen". Ideally the "specification" pattern wold be implemented on top of the repositories to allow flexible filtering.

### Convenience actions
At the moment you have to go into the edit bug ui, uncheck "IsOpen" and save to close a bug.<BR>
It would be useful to be able to do this in the list UI and directly in the details UI

### Localisation 
For speed of development I used string literals anywhere I needed a string (messages, static html). In a production app, I would use string resource files for everything. This would make translation a lot easier if it is ever required in the future.






