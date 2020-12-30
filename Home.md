Welcome to Genocs documentations wiki!
===================

This wiki is intended to recap the main steps required to convert an idea into a software product. The process it is not straightforward ever. There are a lot of variables and these variables, often, are not clear at the beginning. Besides that, the rules and the targets change very often without evaluating the impact of the changes.

To design and correctly implement a project it is necessary to have a clear and deeply knowledge of different areas, technologies, tools, and above all, the right mindset.


## Golden Rules
Before starting to do anything, do not forget to apply these general golden rules!

- DRY (Don't repeat yourself)
- KISS (Keep It Simple Stupid)

and remember:

> - The best and fastest way to do something is do not.
> - So before start, ask to yourself: **it is really needed**?


## Setup the Idea
This stage shoud describe the idea behind the product. The market analysis, the MVP (Minimum Viable Product) definition and the identification of KPI. 

## Project management
- [[Atlassian] Jira](https://www.atlassian.com/software/jira)
- [[Atlassian] Trello](https://trello.com/)
- [Figma](https://www.figma.com/)
- [[Microsoft] VSTS](https://dev.azure.com/)
- Microsoft Project


## Architecture
- Clean Architecture patterns
- Microservise Architecture


## DevOps

### Source code Versioning
The source code versioning is the repository where different developers stores the result of their work. This tool could and should be used even when the development team is composed by few members even only one.

These repositories allows to store projects both in a public and private fashion. The most importants one are: 
- [[Atlassian] Bitbutchet](https://bitbucket.org/)
- [GitHub](https://github.com/)
- [[Microsoft] VSTS](https://azure.microsoft.com/en-us/services/devops/)

### CI/CD (Continuous Integration / Continuous Deploy) (How to build tests and run)
- [Circle CI](https://circleci.com/)
- [Travis CI](https://travis-ci.com/)
- [[Microsoft] Azure Devops](https://dev.azure.com/)

### Package manager (How store the artifacts)
- [NuGet](https://www.nuget.org/) [.NET]
- [MyGet](https://www.myget.org/) [.NET]
- [DockerHub](https://hub.docker.com/) [Container registry]
- Private Repository


## The platforms (Where the solution is executed)

- Local [StandAlone local Application]
- Device [Mobile and/or Embedded Application]
- On-Prem
- Public Cloud
	- [Azure](https://portal.azure.com/)
	- [AWS](https://aws.amazon.com/)
	- [Google Cloud](https://cloud.google.com/)
	- [Digital Ocean](https://cloud.digitalocean.com/)

### The external services (What kind of infrustructure the services are needs)

- Datastore
    - [MongoDB](https://www.mongodb.com/)
    - [Elastic Search](https://www.elastic.co/)
    - [Google Firebase Database](https://firebase.google.com/products/realtime-database)
    - [Neo4j](https://neo4j.com/)
    - [Microsoft SQL Server](https://www.microsoft.com/en-us/sql-server)
    - [Oracle database](https://www.oracle.com/database/) 
	
- Enterprice message broker
    - [RabbitMQ](https://www.rabbitmq.com/)

- Enterprice Service Bus
	- [Particular-NServicebus](https://particular.net/)
	- [MassTransit](https://masstransit-project.com/)
	- [Rebus](https://github.com/rebus-org/Rebus/)
	- [RawRabbit](https://github.com/pardahlman/RawRabbit/)


- Mail sender
- SMS sender
- Notification services

## Software development

- Backend services
- Frontend Services
- Mobile and Embedded
- Machine learning 
- Data analysis and processing

### Backend services

## Programming languages
- C/C++
- .NET C#
- html/css
- kotlin
- GO
- Python
- nodejs
- Java
