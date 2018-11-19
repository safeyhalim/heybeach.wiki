## About Heybeach
Heybeach is a service that allows users to upload and download beach photos. The service should be accessed via a RESTful API which is available to authenticated client applications

## Architectural Decisions
1. **Service**: Implemented in Java and Spring Boot. While Spring/Java might not be the best choice for a proof of concept prototype, they have their merits when it comes to building a scalable and easy to extend software. Extendibility and scalability should be a priority while building a minimum viable product so that if business decides not to pivot, the MVP can be further developed without the need of throwing any code or technology away. The Java/Spring stack surves that purpose. Spring security provides a stable and easy to use infrastructure to include OAuth and securing the API endpoints
2. **Data Storage:** MySQL is used for the MVP as it's free and easy to use and a familiar technology. Could be replaced by a NoSQL technology like MongoDB in a future release 
3. **Deployment:** Pivotal Web Services (PWC) was the PAAS service of choice to deploy the Heybeach minimum viable product, since it's free and easy to use with a Spring boot application. It can be automatically deployed on a publicly available and secured endpoint just by few clicks in the IDE. PWC also supports MySQL as a service and the deployment of the Spring Boot backend instantiates the schema. So no data or schema need to be imported or seperately deployed. While PWC servces the purpose of a proof of concept, we may opt for a solution that gives us more control over the deployment lifecycle. E.g. a dockerized container on Amazon AWS. But due to the time limilation, PWC was chosen

## System Architecture
Heybeach has a layered architecture where there is a separation of concerns between the Model - Controller - and the Service layers. One additional layer: the Config layer responsible for configuring the application security and the other three layers. The architecture diagram below gives an overview of Heybeach system architecture and the dependencies between the different subsystems depicted in the diagram as large packages
<a href="https://ibb.co/bQO8qL"><img src="https://preview.ibb.co/daqoqL/heybeach-architecture.png" alt="heybeach-architecture" border="0" /></a><br>
The addition of new features, services can be done without almost any breaking changes. The use of the repository pattern on top of an ORM layer makes it easy to change the underlying database technology either by using a relational database technology other than MySQL, or using a different ORM layer altogether with a NoSQL database  technology like MongoDB. Another example of the adaptation to change offered by the Spring Boot stack.

## Data Model
For the MVP, Heybeach has a simple schema that includes currently 2 entities (tables): user, and photo with a One(user) --> to --> Many(photo) relationship modeling the fact that one user can have several photos and that user is the owner (the uploader) of the photo. The addition of features such as tagging multiple users in one photo or creating of that a user can create album of photos of the MVP.

## Security
Heybeach API endpoints are secured via an OAuth token bearer corresponding to an authenticated user. This is implemented using [Spring Security](https://spring.io/projects/spring-security) - OAuth2 - and JWT