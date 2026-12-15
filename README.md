# Football Talent | Football Talent Discovery and Transfer Platform

A Persian web application for football and futsal talent profiles, expert evaluation, and professional connections among athletes, clubs, and experts. This repository presents the product scope and a selected visual; the private source code is not published.

## Product visual

### Public website home

![Football Talent website home preview](screenshots/website-home-desktop.png)

The screenshot is a crop of the public homepage, captured without signing in and with JavaScript disabled. It contains no account or user data.

## Product scope

- Sports profiles and role-based journeys for talent, clubs, and experts.
- Evaluation, profile review, talent discovery, and support workflows.
- Search, advertisements, subscriptions, and orders around the core discovery experience.
- A Persian-language web experience.

## Technology

Based on the project structure: Python and Django for the backend, PostgreSQL and Redis in the test environment, and JavaScript with HTML/CSS for the web interface.

## Reported test results

The local test report dated 2026-07-13 records:

- Django tests: 90/90 passed.
- Manual end-to-end scenarios: 77/77 passed.
- A 30-minute stable run with 100 concurrent clients recorded p95 latency of 959.95 ms and passed its defined threshold for that test profile.
- A separate unpaced saturation run did not meet its latency threshold and encountered a health-check timeout. These figures are not a production capacity guarantee or an unlimited-load claim.

The underlying reports and raw test artifacts are intentionally omitted; the figures above summarize results recorded in the workspace.

## Release scope

This repository contains only project descriptions and one interface image. It excludes source code, contracts, internal documents, full reports, data, user profiles, identity documents, credentials, environment configuration, service endpoints, deployment files, invoices, and contracts. No redistribution license is granted for the proprietary source.
