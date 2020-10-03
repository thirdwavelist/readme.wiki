## Objective

Objective goes here.

## Background

Background information goes here.

## Note
Any additional note.

## Goals

##### Goal one.
- Sub-goal one.

##### Goal two.
- Sub-goal one.
- Sub-goal two.

## Non-Goals
- Non-goal one.
- Non-goal two.

## Overview

Description.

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

#### Java micro-service with Spring, GraphQL and k8 on GCP
The main idea of this solution was to validate the maintainability, scalability and cost of using the Spring framework and GraphQL. The solution was more costly with the given setup (estimated monthly cost was [58 US dollars](https://cloud.google.com/products/calculator/#id=3b8d81cc-aea3-448a-9932-55a4c639ba3f) and actual didn't fall too far away from that, with 17.8 US dollars for the 10 days it was running between April 20 - 30.). From maintainability and extensibility perspective the Spring framework was a bit limited. While it did offer plug-in based system with its extension libraries (like the one for GraphQL) it does not give access to the middleware layer needed to adjust for the individual use-cases. Kubernetes (k8s) was definitely a success and the configuration is easy to maintain, version control and overview. While GraphQL seems like a good approach, the integration with web and app is harder than it looks, given the non-mature ecosystem around it compared to other alternatives.

See PoC on [GitHub](https://github.com/thirdwavelist/barista-backend).

## Future direction
Future direction details go here.

## Document History

| Date | Author | Description |
| ---- | ------ | ----------- |
| 03-10-2020 | @anthonymonori | Initial skeleton for the document |