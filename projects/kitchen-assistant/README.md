# Personal Sous Chef · Calotter

**Household food management, from kitchen inventory to the dinner table.**

[Portfolio](../../README.md) · [GitHub repository](https://github.com/Chase7070/PersonalSousChef) · [Setup and current status](https://github.com/Chase7070/PersonalSousChef#readme)

Calotter connects shared household inventory, AI-assisted recipe planning, guided cooking, and nutrition tracking in a Flutter mobile application backed by Spring Boot. Originally developed by the University of Auckland COMPSCI 778 A-team, it is now available as a personal continuation for further development and portfolio presentation.

<p align="center">
  <img src="images/app-overview.png" width="650" alt="Six Calotter screens: nutrition dashboard, recipes, profile, inventory, cooking instructions, and ingredient scanning">
</p>

*Original internship final report, February 2026, Figure 7. Top row: dashboard, recipes, profile. Bottom row: inventory, cooking instructions, ingredient scanning. These historical screens are not evidence of an end-to-end test of the cleaned repository.*

## My contribution

I worked as a Software Intern within a cross-functional team, contributing to mobile feature development and integration across Flutter and Spring Boot components. My work included debugging, functional and user-flow checks, and participation in pull requests and code reviews.

The application scope below represents the team’s work. The public continuation preserves that origin and does not present the whole application as a solo project.

## A connected kitchen workflow

| Step | Application scope |
| --- | --- |
| Share a household | Accounts, membership, invitations, and shared kitchen information |
| Track what is available | Ingredients, spices, utensils, leftovers, and inventory deductions |
| Plan a meal | AI-assisted recipe generation based on kitchen inputs and preferences |
| Cook | Recipe steps with voice and gesture interaction services |
| Record nutrition | Intake records, estimates, and daily summaries |
| Recognise ingredients | Bundled YOLO TensorFlow Lite model and a separate cloud-recognition integration |

These are source implementations; platform support and complete user flows still require validation in this repository version.

## Profile and navigation experience

<p align="center">
  <img src="images/dashboard-navigation.png" width="300" alt="Nutrition dashboard with expanded Otter navigation for Home, Recipes, Add, Kitchen, and Me">
</p>

*Original report, Figure 8: expanded Otter navigation on the nutrition dashboard.*

The report’s frontend-integration section describes a floating **Otter navigation** component with tooltip bubbles, connecting Home, Recipes, Add, Kitchen, and Me across features developed by different team members. The **passport-style profile**, visible in the top-right panel of the overview, includes page-flip animations and coordinated Settings, Invite, and Edit Profile screens.

These details describe the original project; animations and interactions have not yet been reverified in the cleaned copy.

## Architecture and technical choices

```text
Flutter mobile app
  ├── Camera, voice, and gesture services
  ├── Local YOLO TFLite ingredient recognition
  └── REST API → Spring Boot modules
                  ├── Users and households
                  ├── Inventory
                  ├── Cooking and recipes
                  └── Nutrition and intake
                       ↕
                  PostgreSQL / AI integrations
```

| Layer | Technologies |
| --- | --- |
| Mobile | Flutter, Dart, local flutter_vision package |
| Backend | Java 17, Spring Boot 3.2, Maven multi-module build |
| Persistence | Spring Data JPA, Hibernate, PostgreSQL 15 |
| AI services | Spring AI / Gemini and Groq |
| Local infrastructure | Docker Compose for PostgreSQL |

Domain modules separate household, inventory, cooking, and nutrition concerns. The bundled recognition model can be loaded without retraining; no model-accuracy or device-performance claim is made.

## Project status and next steps

The public repository is a **development baseline**. Source and publication configuration have been inspected, but this cleaned copy has not yet been built or tested end to end. Next steps include reproducible setup, authentication and resource-ownership fixes, application tests, and frontend configuration improvements. The legacy deployment workflow is disabled.

See the [repository’s validation table](https://github.com/Chase7070/PersonalSousChef#validation-and-next-milestones) for specific limitations and the planned verification flow.

**Image source and attribution:** `docs/images/` in the public repository, extracted from Figures 7 and 8 of the original internship report. The source README states that team code and materials are published with permission; third-party notices remain in the source project.

[Back to portfolio](../../README.md)
