# Personal Sous Chef · Calotter

**Photograph ingredients, plan meals, cook hands-free, and track calories.**

[Portfolio](../../README.md) · [GitHub repository](https://github.com/Chase7070/PersonalSousChef) · [Setup and current status](https://github.com/Chase7070/PersonalSousChef#readme)

Calotter connects photo-based ingredient recognition with shared household inventory, AI-assisted meal planning, voice and gesture cooking controls, and calorie and macronutrient tracking. The Flutter client and modular Spring Boot backend bring these steps into one kitchen workflow, with the aim of making available food easier to use and reducing waste. Originally developed by the University of Auckland COMPSCI 778 A-team, it is now available as a personal continuation for further development and portfolio presentation.

<p align="center">
  <img src="images/app-overview.png" width="650" alt="Six Calotter screens: nutrition dashboard, recipes, profile, inventory, cooking instructions, and ingredient scanning">
</p>

*Original internship final report, February 2026, Figure 8. Top row: dashboard, recipes, profile. Bottom row: inventory, cooking instructions, ingredient scanning. These historical screens are not evidence of an end-to-end test of the cleaned repository.*

## My contribution

I worked as a Software Intern within the University of Auckland COMPSCI 778 A-team, contributing to both **frontend interaction design and implementation** and **backend architecture and APIs**. I designed and implemented the initial interactive Otter floating navigation, including its expandable menu and tooltip bubbles, establishing the foundation for navigation across the app. My responsibilities included:

| Area | My contribution |
| --- | --- |
| Frontend interaction design and navigation | Designed and implemented the initial interactive Otter floating navigation, including its expandable menu and tooltip bubbles, to connect the app’s main sections. |
| Flutter profile experience | Developed the passport-style profile with page-flip animations and coordinated Settings, Invite, and Edit Profile styling. |
| Backend foundation | Set up the initial Spring Boot backend and Maven business-module structure, worked on the JWT authentication framework, and refactored the user-to-household data relationship. The current authorization gaps are listed below; this is not a claim of production-ready security. |
| Shared kitchen APIs | Implemented household invitations and inventory CRUD services, including reference-vocabulary validation to keep ingredient data consistent across integrations. |
| Cooking interaction | Coordinated speech recognition and text-to-speech, refactored cooking state for independent multi-dish timers, and added cooldown/debouncing mechanisms to support gesture stability. |
| Integration and hand-off | Connected frontend features with backend services and contributed the initial homepage nutrition backend foundation, with subsequent feature work handled by other contributors. |

These are report-documented responsibilities from the original team project, not new validation results for the cleaned copy. Teammates contributed specialist features including AI menu generation, nutrition tracking, and pose detection; I do not claim the complete application or recognition models as individual work.

The application scope below represents the team’s work. The public continuation preserves that origin and does not present the whole application as a solo project.

## A connected kitchen workflow

**Photo → review ingredients → shared inventory → meal plan → guided cooking → intake tracking.**

### Photo recognition with two modes

The Add Items screen offers **Local Scan** and **Cloud AI**:

- **Local Scan:** runs the bundled YOLO TensorFlow Lite model on the device to detect ingredient labels and derive item counts. The model and labels are included; retraining is not required for application use.
- **Cloud AI:** sends an image to Gemini's multimodal API to identify ingredients and estimate quantities and units. This is a separate cloud model integration, not a second local model.
- **Review before saving:** a confirmation screen lets the user review and correct detected ingredients before adding them to inventory.

The cleaned client has an empty cloud-vision API key, so that mode is disabled until a suitable credential-handling implementation is configured. Moving credential-bearing cloud calls to the backend is planned. Recognition accuracy and device performance have not been measured in this copy.

### Recipes grounded in the kitchen

The recipe-generation context includes household inventory, ingredient expiry status, available utensils, and dietary inputs. It gives the AI service information about the actual kitchen rather than only a free-text recipe request. The implementation marks ingredients nearing expiry, supporting the project's food-waste-reduction goal; no measured reduction in waste is claimed.

Dietary preference conflicts and guest restrictions still have unfinished handling. These inputs must not be presented as a verified allergy-safety guarantee.

### Hands-free cooking and independent timers

Cooking services combine **speech-to-text commands**, **text-to-speech feedback**, and **gesture controls** for navigating the cooking experience. Timers are tracked independently by dish and step, with pause/resume handling, so multiple dishes need not share a single countdown. Gesture cooldown and UI debouncing aim to reduce repeated or accidental actions; real-device robustness still needs verification.

### Calories, macronutrients, and food use

The backend includes a **Groq-based nutrition estimator** that uses food names and portion descriptions to estimate energy in kcal, protein, fat, and carbohydrates. Intake records and daily summaries support tracking consumption against nutrition targets.

Cooking completion also includes inventory deductions and leftover records, connecting meal preparation to later food use and intake logging. Nutrition values are estimates, not laboratory measurements. The current cooking-completion code assumes a fixed total dish weight, so weight-based nutrition and leftover calculations need further validation.

### A shared household kitchen

Household membership, invitation codes and QR joining, household switching, and shared inventory support multiple people managing the same kitchen. Inventory covers ingredients, spices, utensils, and leftovers. Access-control improvements remain necessary before exposing the backend as a public service.

These capabilities are represented in source code; complete user flows and platform support have not yet been verified in this repository version.

## Profile and navigation experience

<p align="center">
  <img src="images/dashboard-navigation.png" width="300" alt="Nutrition dashboard with expanded Otter navigation for Home, Recipes, Add, Kitchen, and Me">
</p>

*Original report, Figure 7: expanded Otter navigation on the nutrition dashboard.*

I was responsible for the **initial design and implementation of the interactive Otter floating navigation** shown above. Its expandable menu and tooltip bubbles connect Home, Recipes, Add, Kitchen, and Me, providing a consistent navigation foundation across features developed by different team members. The original report describes this frontend contribution alongside the profile experience. The **passport-style profile**, visible in the top-right panel of the overview, includes page-flip animations and coordinated Settings, Invite, and Edit Profile screens.

These details describe the original project; animations and interactions have not yet been reverified in the cleaned copy.

## Architecture and technical choices

```text
Flutter mobile app
  ├── Camera, voice, and gesture services
  ├── Local YOLO TFLite ingredient recognition
  ├── Gemini cloud vision (credential removed in cleaned copy)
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
| AI services | Gemini for cloud image analysis and recipe generation; Groq for nutrition estimation |
| Local infrastructure | Docker Compose for PostgreSQL |

Domain modules separate household, inventory, cooking, and nutrition concerns. The bundled recognition model can be loaded without retraining; no model-accuracy or device-performance claim is made.

## Project status and next steps

The public repository is a **development baseline**. Source and publication configuration have been inspected, but this cleaned copy has not yet been built or tested end to end. Next steps include reproducible setup, authentication and resource-ownership fixes, application tests, and frontend configuration improvements. The legacy deployment workflow is disabled.

See the [repository’s validation table](https://github.com/Chase7070/PersonalSousChef#validation-and-next-milestones) for specific limitations and the planned verification flow.

**Image source and attribution:** `docs/images/` in the public repository, extracted from Figures 7 and 8 of the original internship report. The source README states that team code and materials are published with permission; third-party notices remain in the source project.

[Back to portfolio](../../README.md)
