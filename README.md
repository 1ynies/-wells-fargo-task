# Wells Fargo Job Simulation - Task 2
<img width="737" height="225" alt="Screenshot from 2025-11-23 00-51-32" src="https://github.com/user-attachments/assets/ceac2081-1d29-4a9a-a653-3ee11a7b1839" />


## Project Overview
This project is part of Wells Fargo's software engineering job simulation program by Forage. The main objective is to implement a data model using Java and the Spring framework. Specifically, you implement the entities and their relationships as per a provided data model within a starter Spring application.

## Task Description
You are required to implement your data model following these guidelines:
- Create one Java class per entity in the `entities` directory.
- Annotate each class with `@Entity` from `javax.persistence`.
- Each entity must have an auto-generated primary key annotated with `@Id` and generation strategy.
- Every instance variable must have an appropriate JPA annotation:
  - `@Column` for simple fields
  - Relationship annotations such as `@ManyToOne` or `@OneToMany` where applicable.
- Each class should have a constructor initializing all instance variables except the auto-generated ID.
- Provide getters and setters for all instance variables (no setter for the ID is required).
- Use the provided sample entity as a reference.

## Project Structure and Data Model
The project contains these main entities representing the data model for managing clients, portfolios, securities, and advisors:

### Advisor
- Fields: `advisorId` (PK), `firstName`, `lastName`, `address`, `phone`, `email`
- Relationships: One advisor manages many clients (`@OneToMany`)

### Client
- Fields: `clientId` (PK), `advisor` (FK), `firstName`, `lastName`, `address`, `phone`, `email`
- Relationships: Each client has an advisor (`@ManyToOne`)
- One client can have multiple portfolios (`@OneToMany`)

### Portfolio
- Fields: `portfolioId` (PK), `client` (FK), `creationDate`
- Relationships: Each portfolio belongs to one client (`@ManyToOne`)
- One portfolio can hold many securities (`@OneToMany`)

### Security
- Fields: `securityId` (PK), `portfolio` (FK), `name`, `category`, `purchasePrice`, `purchaseDate`, `quantity`
- Relationships: Each security belongs to one portfolio (`@ManyToOne`)

## Setup Instructions
1. Fork and clone the starter repository.
2. Download and install [IntelliJ IDEA](https://www.jetbrains.com/idea/).
3. Open the project in IntelliJ.
4. Explore the existing codebase to understand the setup.
5. Build and run the project as needed.

## Implementing the Data Model
- Implement new entity classes or modify existing ones based on your data model.
- Follow JPA entity best practices to annotate classes and fields.
- Use the existing entities as a guide for annotations and structure.
- Commit and push your changes regularly.

## Submitting Your Work
- After completing your implementation, commit and push your changes to your GitHub repository.
- Submit the link to your repository as instructed in the job simulation portal.

## Notes
- This project uses Spring and JPA annotations for ORM mapping.
- The project demonstrates how to model complex business relationships using Java entities.
- Familiarity with Git, IntelliJ IDEA, Spring framework, and Java Persistence API (JPA) is essential.

Good luck with your implementation!
