# Guang Liu — Software Development Portfolio

Junior software developer with project experience across full-stack web applications, mobile development, REST APIs, application security, and data analysis. My main ongoing personal project is **HomeTable**, a community meal-sharing application built with C# / ASP.NET Core, Next.js, and PostgreSQL.

[GitHub](https://github.com/Chase7070) · [Email](mailto:chasetheskyline1001001@gmail.com)

## Selected projects

| Project | Focus | Core technologies | Explore |
| --- | --- | --- | --- |
| **HomeTable · Featured personal project** | Community meal sharing, bookings, and moderation | C#, ASP.NET Core, Next.js, PostgreSQL | [Project story](projects/hometable/README.md) · Source not yet public |
| **Bilingual Subtitle Tools · Personal project series** | English listening, live subtitles, and learning notes on Mac and iPhone | Swift, SwiftUI, Apple Speech, Apple Translation | [Project story](projects/bilingual-subtitle-tools/README.md) · Both repositories private |
| **Personal Sous Chef · Calotter** | Household food management and mobile integration | Flutter, Java, Spring Boot, PostgreSQL | [Project story](projects/kitchen-assistant/README.md) · [Code](https://github.com/Chase7070/PersonalSousChef) |
| **Itinerarium · Journey Pin** | Travel maps, albums, and collaboration | TypeScript, Next.js, Express, MongoDB | [Project story](projects/journey-pin/README.md) · [Code](https://github.com/Chase7070/Itinerarium) |
| **AI Image Generator** | Android API workflows and security hardening | Kotlin, Retrofit, OkHttp, Android Keystore | [Project story](projects/reverse-engineering/README.md) · [Code](https://github.com/Chase7070/compsci702-re-project-chase) |
| **New York, in motion** | Citi Bike usage patterns and geographic analysis | Python, PySpark, pandas, Folium | [Project story](projects/citibike-analysis/README.md) · [Code](https://github.com/Chase7070/nyc-citibike-analysis) |

## Featured personal project — HomeTable

**Homemade meals. Neighbourhood warmth.** My most developed ongoing personal project connects local home cooks with neighbours looking for homemade food. It covers meal discovery, portion bookings, Host confirmation, local pickup, reviews, and moderation across Diner, Host, and Admin workspaces.

**Personal project · Active development · Source repository not yet public**

Current portfolio snapshot: **29 November 2026**.

![HomeTable homepage with neighbourhood meal discovery and search](projects/hometable/images/08-home-desktop.png)

**My role:** project owner and developer, responsible for product scope, full-stack implementation, business rules, and ongoing validation. I migrated the backend from Java / Spring Boot to **C# / ASP.NET Core**, retaining the Next.js frontend and PostgreSQL schema, with Java available as a rollback option.

- **A complete local workflow:** publish meals, discover nearby options, request portions, confirm bookings, and manage reviews and disputes.
- **Business rules behind the interface:** transactional inventory updates, ownership-based access, and booking-state-dependent pickup-address privacy.
- **Recorded local validation:** .NET regression suites and browser acceptance across the three user workspaces, with migration and rollback evidence.

*Screenshots were captured from the .NET test environment using demo identities and data. They do not represent live users or operating metrics. This is a local-first, pickup-first MVP under active development, not a production service.*

[Explore HomeTable: product, screenshots, architecture, and validation](projects/hometable/README.md)

## Bilingual Subtitle Tools — macOS & iOS

**From spoken English to bilingual subtitles and reusable learning notes.** Two related personal applications explore the same listening need through different native interfaces: a Mac desktop tool for system audio, subtitle overlays, and Markdown notes, and an iPhone companion for microphone-based listening and local subtitle history.

**Personal project series · Active development · Both source repositories are private and not publicly available**

**My role:** sole project owner and developer, responsible for the native interfaces, audio and speech integration, asynchronous subtitle handling, and local persistence. The apps use Apple speech recognition and translation frameworks; they are separate platform-specific implementations, not one shared cross-platform codebase.

- **macOS — VoiceSubtitleMVP:** system-audio or microphone input, a bilingual overlay, menu-bar controls, sentence bookmarks, and Markdown session export.
- **iPhone — CinemaSubtitle:** microphone-based English recognition and Chinese translation, adjustable display settings, and locally saved listening history. Lock-screen subtitle support is implemented, with end-to-end device validation still pending.
- **Engineering focus:** handling revised transcripts, preventing stale translations, and keeping live display, history, and saved text consistent.

*Screenshots will be added in a future update. Real audio behaviour and platform-specific limitations are described in the project story.*

[Explore the series: macOS and iPhone applications](projects/bilingual-subtitle-tools/README.md)

## Personal Sous Chef · Calotter

**A shared kitchen, from inventory to cooking and nutrition.** A Flutter application backed by modular Spring Boot services, connecting household food inventory, AI-assisted recipe planning, guided cooking, and nutrition records.

<p align="center">
  <img src="projects/kitchen-assistant/images/app-overview.png" width="520" alt="Calotter screens showing nutrition, recipes, profile, inventory, cooking instructions, and ingredient scanning">
</p>

**My role:** software intern in a cross-functional team, contributing to feature integration, debugging, user-flow checks, and pull-request reviews.

*Original internship-report screenshots. The public continuation is a development baseline; build and end-to-end validation of this cleaned copy remain pending.*

[Explore the project](projects/kitchen-assistant/README.md) · [GitHub repository](https://github.com/Chase7070/PersonalSousChef)

## Itinerarium · Journey Pin

**Turn travel memories into maps you can share.** A full-stack web application for location pins, photo albums, and collaborative map editing, using TypeScript across the frontend and backend with MongoDB and Socket.IO.

![Itinerarium map with a location photo popup and travel album panel](projects/journey-pin/images/photo-albums.png)

**My role:** full-stack development within a university team, including feature work, API integration, debugging, and frontend–backend checks.

*Screenshot from the original individual course report; it does not represent a new runtime verification of the continuation.*

[Explore the project](projects/journey-pin/README.md) · [GitHub repository](https://github.com/Chase7070/Itinerarium)

## AI Image Generator — Android App & Security Hardening

**A prompt-to-image workflow with security built into the client.** A Kotlin Android app that authenticates with an external AI service, displays generated images, and saves them to the gallery.

<p align="center">
  <img src="projects/reverse-engineering/images/car-generation.jpg" width="240" alt="Android app showing a vehicle generated from a text prompt">
  <img src="projects/reverse-engineering/images/cat-generation.jpg" width="240" alt="Android app showing a cat generated from a text prompt">
</p>

**My role:** independently implemented the Android client from the COMPSCI 702 Build phase onward, including API integration, UI state handling, layered architecture, and release-hardening work.

*Development screenshots. Generation depends on an external course service and valid credentials; client-side hardening does not make credentials unrecoverable.*

[Explore the project](projects/reverse-engineering/README.md) · [GitHub repository](https://github.com/Chase7070/compsci702-re-project-chase)

## New York, in motion — Citi Bike Analysis

**Where people ride, when activity peaks, and how user groups differ.** An individual analysis of **439,804 trips from 5–11 May 2019**, retaining **439,445 trips** after cleaning, with geographic visualization and exploratory classification.

![Citi Bike departure heatmap for the May 5–11 study week](projects/citibike-analysis/images/hotspots-hero.png)

**My role:** data preparation, PySpark cleaning, exploratory analysis, mapping, model experimentation, and interpretation. Within this study week, 79 of 782 origin locations account for 31.7% of cleaned departures.

*Report-derived map; © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). Findings describe one week, not annual demand or long-term trends.*

[Explore the project](projects/citibike-analysis/README.md) · [GitHub repository](https://github.com/Chase7070/nyc-citibike-analysis)

## Technical toolkit

| Area | Technologies represented in these projects |
| --- | --- |
| Languages | C#, TypeScript, Java, Kotlin, Swift, Dart, Python, SQL |
| Web, mobile, and desktop | Next.js, React, Tailwind CSS, Flutter, Android SDK, SwiftUI, AppKit |
| Audio and language | Core Audio, AVFoundation, Apple Speech, Apple Translation |
| Backend and storage | ASP.NET Core, Npgsql, Spring Boot, Express, REST APIs, PostgreSQL, MongoDB |
| Data analysis | PySpark, pandas, Matplotlib, Folium, scikit-learn |
| Engineering | Git, code review, Playwright, Jest/Supertest, Docker Compose, Gradle, Maven |

Each project page explains my contribution, application scope, and validation status. The four public projects link to their source repositories. HomeTable and both Bilingual Subtitle Tools repositories remain private; their case studies describe the work without publishing source code. Available images are stored in this portfolio so it can be browsed on its own.
