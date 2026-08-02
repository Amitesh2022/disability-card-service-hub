# Project name

Disability Card Service Hub

## One-sentence benefit

Helps public-service teams review disability card requests and connect people with recognised support.

## Live demo

[Watch the product demo](docs/demo.webm).

## Screenshots

![Product screen](docs/screenshot.png)

## Main features

- Search card requests by service, team or status.
- Add an action with clear required information.
- Move work from draft to review and approval.
- See urgent and completed work at a glance.

## Technology used

React runs the browser experience. Java and Spring Boot provide the shared service.

## Installation instructions

Install Node.js 24 and Java 21. Run `cd backend && mvn spring-boot:run`, then `npm ci && npm run dev` in another terminal.

## Commercial licensing/contact

No commercial licence is included. Contact Amitesh2022 through GitHub to discuss permitted use.

## Business problem and users

People with disabilities need card services and benefits to work clearly across borders. Card service teams, accessibility officers and public-service managers can use this product.

## Key workflows

Review actions, find serious risks, add an owner and move work through review to approval.

## React highlights

React keeps pages, forms, search and live information consistent. Automated checks cover the main screen.

## Java backend highlights

Spring Boot has real list, search, create and update endpoints. It checks information, returns clear errors, provides a health check and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks and stores records, then returns the latest list.

## Accessibility and responsive behaviour

Clear labels, keyboard controls, readable status text and flexible layouts support smaller screens.

## Verification commands

Run `npm test`, `npm run lint`, `npm run build` and `cd backend && mvn test package`.

## Project structure

`src` holds React, `backend` holds Java, and `docs` holds the screenshot and demo.

## Tradeoffs

The demonstration keeps data in memory. A live service would use a secure database and organisation login.

## Roadmap

Add document checks, reminders, several languages, cross-border benefit rules and role-based access.
