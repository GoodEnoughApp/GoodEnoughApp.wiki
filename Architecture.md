# Architecture
## Overview
The application is going to be a 3-layer application, SPA as the client, a server and a CockroachDB database.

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

## Solution design

### High-level Context view
![System View](https://github.com/GoodEnoughApp/GoodEnoughApp/blob/develop/docs/architecture/system-view.jpeg)]

### Container view
![Container View](https://github.com/GoodEnoughApp/GoodEnoughApp/blob/develop/docs/architecture/container-view.jpeg)]

## Non-functional requirements
### Front-end

| Requirement | Description |
|:--|:--|
| Accessibility | We are going to use semantic html, aria-labels, and titles in components to achieve accessibility |
| Capacity | There is no an specific capacity in the application since it's a static website |
| Availability | The application is going to be hosted on Vercel which will distribute it in a CDN, the application is going to rely on a local storage of the browser in case the application goes offline |
| Performance | Most activities are going to run on the device to enable the application to work offline |
| Privacy | TBD |
| Quality | TBD |
| Scalability | The hosting platform will take care of scaling the application |
| Testability | The integration with the api is going to be test and the core components as well |
| Usability | Metrics of contrast, Gestalt Principles are going to be used |
| Security | HTTPS is going to be use as the transfer protocol |

## Assumptions
- The user is going to have a recent phone