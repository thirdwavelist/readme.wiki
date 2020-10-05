## Objective

To create an easy-to-maintain, cost-efficient and secure backend that can be easily interfaced with by different set of clients (Web, Android and iOS). To be able to store, process and retrieve coffee related data.

## Background

Initial implementation of such backend was using Serverless node.js framework that had a 12 step deployment process with a cloudformation step containing: DynamoDB, S3, Lambda and ApiGateway. This was not created in mind for maintainability nor scalability. The project has been dramatically slowed down due to the fact that we had no easy way to extend this system.

## Note
_Any additional note._

## Goals

##### Easy-to-maintain
- From opening a PR on GitHub to deploying it live

##### Cost-efficient
- Doesn't cost more than 2$ per month to run with low to medium traffic (~1-2rps)

##### Secure
- Uses maintained frameworks that can be easily updated
- Provides basic security features (like a rotatable API key, bot detection, DDoS prevention)

##### Can be easily interfaced with by different set of clients
- Provides a public-facing API that can be called by clients

##### To store, process and retrieve coffee related data
- To be able to interface with a storage system

## Detailed Design

#### Detail one
Description of detail one.

#### Detail two
Description of detail two.

## Caveats

#### Caveat one
Short description of caveat one.

#### Caveat one
Description of caveat two.

## Alternatives considered

#### Original approach using Serverless framework, REST and node.js on AWS
As elaborated in the _Background_ section, this solution quickly became outdated, full with security issues flagged by Dependabot and GitHub, and hard to maintain given the 12-step manual deployment step that also required a complete tore-down before a new release with downtime in the meanwhile. The Serverless framework while easy to read, and hides away many complexities behind configuration, it is also harder to debug for the same reason. The REST approach seem to failed here when we weren't sure what data the frontend will need (and it differed from app to web.

See implementation on [GitHub](https://github.com/thirdwavelist/thirdwavelist-api)

#### Java micro-service with Spring, GraphQL and k8 on GCP
The main idea of this solution was to validate the maintainability, scalability and cost of using the Spring framework and GraphQL. The solution was more costly with the given setup (estimated monthly cost was [58 US dollars](https://cloud.google.com/products/calculator/#id=3b8d81cc-aea3-448a-9932-55a4c639ba3f) and actual didn't fall too far away from that, with 17.8 US dollars for the 10 days it was running between April 20 - 30.). From maintainability and extensibility perspective the Spring framework was a bit limited. While it did offer plug-in based system with its extension libraries (like the one for GraphQL) it does not give access to the middleware layer needed to adjust for the individual use-cases. Kubernetes (k8s) was definitely a success and the configuration is easy to maintain, version control and overview. While GraphQL seems like a good approach, the integration with web and app is harder than it looks, given the non-mature ecosystem around it compared to other alternatives.

See PoC on [GitHub](https://github.com/thirdwavelist/barista-backend).

## Future direction
Future direction details go here.

## Document History

| Date | Author | Description |
| ---- | ------ | ----------- |
| 03-10-2020 | @anthonymonori | Initial skeleton for the document |
| 05-10-2020 | @anthonymonori | Added goals and details on the previous implementation |