# Micro Frontend Design Principles

## Autonomous Features

- Each micro\-frontend in your app must be autonomous and independently changeable.
- Each can be independently deployable
- Code isolation: use browser API or the DOM for micro frontends to communicate with each other
- If two or more micro\-frontends share/communicate with each other a lot then there is an argument they should be merged into one
- Base application houses all micro\-frontends
- Base app can raise events to each frontend can listen for
- Backend microservices could be used to communicate with each other and their own frontends

## Team Ownership

- End\-to\-end feature owned by the team \(front\-end and back\-end\) for vertical slice based teams
- Base app could have their own team

## Technology Agnostic

- Each micro frontend could use different frameworks \(e.g. React / Angular / Vue\)

## User Experience

- Performant and fast loading
- Sensible amount of framework \(it might be enough to use static pages\)
- Micro front ends should have invisible boundaries
- Cross browser compatible
- Consistency across versions

## Value Driven

- Each micro frontend is a feature
- Brings value to the customer

## Microservice Driven

- Powered by backend microservices
- Each frontend should have its own backend microservice
