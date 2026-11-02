# Journey Pin (Itinerarium) — Travel Map Web Application

## Project Overview

Journey Pin, named Itinerarium in the project repository, is a university full-stack web application for recording and sharing travel experiences. Users can create interactive travel maps, add location pins, organise photos into journey albums, and collaborate through controlled map sharing.

**University project · February 2025 – June 2025**

## Key Features

- Interactive Leaflet maps with configurable map styles
- Creation and management of travel maps and location pins
- Journey albums with multi-image upload and photo management
- User registration, login, and JWT-based authentication
- Map sharing with read/write access controls
- Real-time collaborative map updates through WebSockets
- Location search and reverse geocoding through OpenRouteService

## Tech Stack

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS, React Leaflet
- **Backend:** Node.js, Express, TypeScript
- **Database:** MongoDB with Mongoose
- **Integration:** REST APIs, Axios, OpenRouteService, Socket.IO
- **Security:** JWT authentication, bcrypt password hashing, map access-control middleware
- **Testing and tooling:** Jest, Supertest, Docker, ESLint

## My Contributions

- Developed and tested full-stack application features within a university project team.
- Worked on debugging, API integration, and frontend–backend functionality.
- Helped validate application behaviour across the React frontend and Node.js/Express backend.

These contribution statements are deliberately limited to the responsibilities described in my CV; the wider feature set above represents the team project rather than work attributed solely to me.

## Screenshots

No application screenshot is included in this MVP. The available repository images are general landing-page artwork rather than screenshots of the working interface.

## Technical Highlights

- A layered Express backend separates routes, controllers, services, Mongoose models, middleware, and shared API types.
- The React frontend uses Context-based state management and dedicated API modules for maps, pins, albums, uploads, sharing, and users.
- Event-driven backend updates and Socket.IO support collaborative map editing, while Jest and Supertest tests cover backend routes, controllers, services, middleware, and models.

[Back to portfolio](../../README.md)

