# COMPSCI 702 — Android Reverse Engineering and Security

## Project Overview

This University of Auckland COMPSCI 702 project combines Android application development with reverse-engineering and application-security work. From the Build phase onward, I independently developed the Kotlin Android client that communicates directly with a course server through an authentication and image-generation flow, together with its build, security, and fortification documentation.

The portfolio description is intentionally high level. It does not disclose tokens, secrets, private source code, or unverified security results.

## Key Features

- Android interface for submitting an image-generation prompt
- Authentication and image-generation API requests
- Image preview and saving to the device gallery
- Documented debug and release build workflows
- Release hardening through code and resource shrinking
- Security documentation covering current controls and planned improvements

## Tech Stack

- Kotlin and Android SDK
- Gradle Kotlin DSL
- Retrofit and OkHttp for HTTP communication
- Gson for JSON handling
- Kotlin coroutines
- R8/ProGuard and Android resource shrinking
- Git and GitHub documentation workflows

## My Contributions

- Independently designed and implemented the Android application from the Build phase onward.
- Built the prompt-to-result workflow, including authentication, image-generation requests, UI state handling, image preview, and gallery saving.
- Structured the client into network, repository, domain, and UI/ViewModel layers.
- Configured debug and release builds and implemented the repository’s R8/ProGuard and resource-shrinking work.
- Wrote the setup, build, repository-structure, secret-handling, and security-fortification documentation.

This ownership statement applies to the Build phase and subsequent work represented in this repository; it does not attribute unrelated team deliverables to me.

## Screenshots

The private repository does not currently contain a suitable application screenshot. No synthetic screenshot has been added.

## Technical Highlights

- The client separates network models, API interfaces, repository logic, domain behaviour, and UI/ViewModel code.
- Retrofit defines the `/auth` and `/generate_image` calls, while networking configuration and interceptors handle client communication concerns.
- The release configuration uses R8/ProGuard and resource shrinking, with release logging reduced; additional network and integrity protections are documented as planned rather than presented as completed.

[Back to portfolio](../../README.md)
