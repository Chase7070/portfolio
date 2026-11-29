# Itinerarium · Journey Pin

**Travel maps, photo memories, and shared journeys.**

[Portfolio](../../README.md) · [GitHub repository](https://github.com/Chase7070/Itinerarium) · [Local setup](https://github.com/Chase7070/Itinerarium#local-development)

Itinerarium is a full-stack web application for recording travel experiences through interactive maps, location pins, and photo albums. Users can share maps and collaborate with controlled access. It began as the University of Auckland CS732 Team Hooks Squad project; the public repository is a personal continuation of that team baseline.

![Interactive travel map with location search and pin management](images/map-pins.png)

*Original course-project screenshot from Guang Liu’s individual report. All screenshots on this page document the application at the time of that report, rather than a new verification run.*

## My contribution

- Developed full-stack features within the university project team.
- Worked on API integration, debugging, and frontend–backend functionality.
- Helped test application behaviour across the React frontend and Express backend.

The features below describe the team application. They are not attributed solely to me; the continuation records subsequent work separately from the imported baseline.

## Application walkthrough

### Organise journeys and locations

The dashboard brings together the user’s maps and profile overview. Within a map, users can search for locations, create pins, and manage travel destinations.

![Dashboard showing travel maps and profile overview](images/dashboard.png)

### Connect photos to places

Photo albums and multi-image uploads link travel memories to map locations. A location popup previews photos while the album panel provides access to the collection.

![Location popup and travel photo album management panel](images/photo-albums.png)

### Create an account and share a map

Registration supports an avatar, while map-sharing controls provide visibility settings and collaborator roles. Socket.IO supports collaborative updates in the inherited application.

<table>
  <tr>
    <td valign="top"><img src="images/registration.png" width="460" alt="Account registration form with avatar upload"><br><strong>Account registration</strong></td>
    <td valign="top"><img src="images/sharing-settings.png" width="220" alt="Map visibility options and collaborator invitation roles"><br><strong>Sharing and access</strong></td>
  </tr>
</table>

## Engineering highlights

| Area | Implementation |
| --- | --- |
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, React Leaflet |
| Backend | Express 5 and TypeScript; routes, controllers, services, and models |
| Persistence | MongoDB and Mongoose |
| Collaboration | Socket.IO for shared map updates |
| Integration | REST API clients, image uploads, OpenRouteService location search |
| Verification tooling | Jest/Supertest backend tests, ESLint, TypeScript checks, build commands |

TypeScript across both applications supports consistent API work. Dedicated frontend API clients and backend service layers separate map, album, upload, sharing, and account responsibilities.

## Project status and source

The repository contains local development and verification instructions. Its inherited features should not be read as a claim that every flow has been verified in the continuation. Docker configuration is development scaffolding; no live deployment is claimed.

- [Source README and setup](https://github.com/Chase7070/Itinerarium#readme)
- [Team origin and licensing notes](https://github.com/Chase7070/Itinerarium/blob/main/PROVENANCE.md)

**Image source:** `docs/screenshots/` in the source repository, extracted from Figures 3–6 and 10 of Guang Liu’s individual report. Copies are retained here for portfolio browsing.

[Back to portfolio](../../README.md)
