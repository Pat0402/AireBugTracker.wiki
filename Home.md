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
I took the specification literally so the models are as described, the only assumption I made was that a bugs Title must be unique.

![image](https://user-images.githubusercontent.com/10773429/193591239-98353447-28aa-499a-8c9d-a9bdce6f2949.png)

## API
A dotnet 6 Web API, uses dependency injection to inject the 3 layers mentioned above. It comes with

## CI

There is a basic CI step that builds and runs unit tests using github actions, this triggers on a PR and Merge

## Testing
Primarily unit tests for the service and repository layer methods. The repo layer uses an in memory db and the service layer mocks out the repo methods.
There is no custom javascript code used in the web app so I used manual testing with google chrome for the UI (normally I would test all latest browsers).
It would be nice to add integration testing but I deemed it out of scope for this project given time constraints.

##DB migrations
They can be generated and applied to your local sql server instance with Add-Migration and Update-Database commands. If using docker, currently the latter needs to be run with -script and applied manually through sql server management studio, as there are no migrations to apply, EF with auto create the db on first access from either application. 





