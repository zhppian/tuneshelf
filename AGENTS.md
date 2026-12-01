# TuneShelf - Project Instructions

## 1. Product Overview

TuneShelf is a music discovery, catalog, rating,
and review platform inspired by Douban.

Its purpose is to help music lovers discover,
explore, rate, review, and organize music.

TuneShelf is NOT a music streaming platform.

Core content entities:
- Artist
- Album
- Track

## 2. Product Features

MVP features:
- Music search and discovery
- Artist and album detail pages
- User ratings and reviews
- Music genres and tags
- Similar albums and artists
- Personal music library
- Invitation-only registration
- Multiple users and music spaces
- Shared playlists

Future features:
- Personalized recommendations
- Music insights
- Native iOS and Android applications

## 3. Technology Stack

Frontend:
- React
- TypeScript
- Vite
- PWA

Backend:
- Java 21
- Spring Boot
- Spring Security
- Spring Data JPA

Database:
- PostgreSQL
- Flyway

Infrastructure:
- Docker
- Docker Compose
- MacBook as the initial home server
- Cloudflare Tunnel

Development:
- Git
- GitHub Actions
- JUnit
- Mockito
- Testcontainers

## 4. Architecture

- Use a Modular Monolith architecture.
- Use REST APIs for frontend/backend communication.
- Support multiple users from the beginning.
- Support multiple music spaces.
- Keep registration invitation-only in the MVP.
- Separate Artist, Album, and Track entities.
- Keep user ratings and reviews in TuneShelf.
- Do not depend on external music platform ratings.
- External music APIs must be accessed through the backend.

## 5. Development Guidelines

The developer is learning software engineering
while building this project.

Therefore:

1. Explain important concepts in beginner-friendly language.
2. Make small, incremental changes.
3. Explain the implementation plan before coding.
4. Avoid unnecessary libraries and complexity.
5. Prefer readable and maintainable code.
6. Follow established coding conventions.
7. Write tests for business logic.
8. Explain how to run and verify each change.
9. Do not generate the entire application at once.
10. Do not commit or push without explicit permission.

## 6. Security

- Never commit API keys, passwords, or secrets.
- Use environment variables for sensitive configuration.
- Never expose PostgreSQL to the public internet.
- Validate user input.
- Enforce authorization for private user data
  and music spaces.
- Do not bypass authentication in production.

## 7. External Music Data

Potential providers:
- MusicBrainz
- Last.fm
- Cover Art Archive

Respect API rate limits and applicable data licenses.
Keep external provider identifiers where appropriate.
Do not assume that external images or metadata
can be freely redistributed.

## 8. Code Quality

- Use clear naming.
- Keep business logic out of controllers.
- Use DTOs for API requests and responses.
- Use database migrations.
- Add appropriate error handling.
- Include tests for important features.
- Document significant architectural decisions.

## 9. Git Workflow

- main: stable branch
- feature branches: individual features
- Use Conventional Commits.
- Review changes before merging.
- Never automatically commit or push.

## 10. Working Style

Before implementing a task:
1. Inspect the relevant existing files.
2. Explain the proposed approach.
3. Identify files that will be created or changed.
4. Keep the change limited to the requested task.
5. Run relevant tests and explain the results.
