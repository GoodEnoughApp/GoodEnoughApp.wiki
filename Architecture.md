# Architecture
## Overview
The application is going to be a 3-layer application, SPA as the client, a server and a CockroachDB database, we also are going to use a scheduler to run a task everyday that is going to send the users a list of the products that are about to expired.

## Technology Stack
### Front-end
#### Languages
- Javascript 
- Typescript

#### Tools
- React
  - React Router
  - Workbox
- TSLint
- Jest

#### Infrastructure
- Vercel 

### Back-end
#### Languages
- JavaScript
#### Tools
- Express.js
- Prettier 
- Jest/Mocha
- CockroachDB (PostgreSQL)
#### Infrastructure
- Heroku

## Solution design

### High-level Context view
![System View](https://github.com/GoodEnoughApp/GoodEnoughApp/blob/develop/docs/architecture/system-view.jpeg)]

### Container view
![Container View](https://github.com/GoodEnoughApp/GoodEnoughApp/blob/develop/docs/architecture/container-view.jpeg)

## Non-functional requirements
### Front-end

| Requirement | Description |
|:--|:--|
| Accessibility | We are going to use semantic html, aria-labels, and titles in components to achieve accessibility |
| Capacity | There is no specific capacity in the application since it's a static website |
| Availability | The application is going to be hosted on Vercel which will distribute it in a CDN, the application is going to rely on the local storage of the browser in case the application goes offline |
| Performance | Most activities are going to run on the device to enable the application to work offline |
| Privacy | Sensitive files are going to be hidden |
| Scalability | The hosting platform will take care of scaling the application |
| Testability | The integration with the api is going to be test and the core components as well |
| Usability | Metrics of contrast, Gestalt Principles are going to be used, Application is responsive |
| Security | HTTPS is going to be use as the transfer protocol |

### Back-end

| Requirement | Description |
|:--|:--|
| Capacity | 1 Dyno (512MB RAM), CockroachDB - 5GB storage with 250M requests/month |
| Availability | The application will be built on NodeJS and hosted on Heroku. The application will work with CockroachDB for database connections. |
| Privacy | Password encryption and APIs authentication |
| Scalability | CPU-intensive task(s) will be handled by using Redis(caching). Each feature will have a separate module that can be taken apart from the main module and be used as a standalone microservice. |
| Testability | Automated testing including Unit and Integration tests. |
| Security | The backend will be hosted on a secured server providing SSL. |
| Quality | Data validation will be provided and the expiration date shall have a default value based on category type, to be used if the input data is missing. 
## Assumptions
- The user is going to have a recent phone (Less than 3 years old)
- The user is going to be in an area with a good internet connection
- The user is going to use a recent browser (Less than 2 years old)
- The application demand will not exceed cloud hosting free limits