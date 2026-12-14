# Football Talent | Football Talent Discovery and Transfer Platform

A portfolio case study for a Persian web application focused on athlete profiles, expert evaluation, and professional connections among football and futsal talent, clubs, and experts. This repository presents the product scope and selected visuals; the private source code is not published.

## Product visuals

### Public website home

![Football Talent website home preview](screenshots/website-home-desktop.png)

### Interactive 3D kickoff demo

![3D kickoff demo preview](screenshots/kickoff-3d-demo.png)

The homepage screenshot was captured from the public website without signing in and with JavaScript disabled. The 3D demo was rendered locally from static workspace assets; it did not connect to an API, database, or external service.

## Product scope

- Sports profiles and role-based journeys for talent, clubs, and experts.
- Evaluation, profile review, talent discovery, and support workflows.
- Search, advertisements, subscriptions, and orders around the core discovery experience.
- Persian web experience and a 3D football demo.

## Technology

Based on the project structure: Python and Django for the backend, PostgreSQL and Redis in the test environment, JavaScript and HTML/CSS for the web interface, and Three.js for the 3D demo.

## Reported test results

The local test report dated 2026-07-13 records:

- Django tests: 90/90 passed.
- Manual end-to-end scenarios: 77/77 passed.
- A 30-minute stable run with 100 concurrent clients recorded p95 latency of 959.95 ms and passed its defined threshold for that test profile.
- A separate unpaced saturation run did not meet its latency threshold and encountered a health-check timeout. These figures are not a production capacity guarantee or an unlimited-load claim.

The underlying reports and raw test artifacts are intentionally omitted; the figures above summarize results recorded in the workspace.

## Release scope

This repository contains only project descriptions and two interface images. It excludes source code, contracts, internal documents, full reports, data, user profiles, identity documents, credentials, environment configuration, service endpoints, deployment files, invoices, and contracts. No redistribution license is granted for the proprietary source.
