# Requirements: Costume Lab

## Overview
A single-page web app that suggests three Halloween costumes from user preferences. Built for Kiroween Costume Contest: a haunting UI that is polished and fun, with real function.

## User Personas
- **Solo student**: wants one costume, low budget, scary 3/5
- **Group friend**: needs matching pair/group ideas with shared materials

## User Story 1: Generate costumes
As a user, I want to enter occasion, scariness, budget, group size and materials, so that I get three buildable costume ideas.
### Acceptance Criteria
WHEN the user submits the form THEN the system SHALL show exactly three suggestions matching the filters as closely as possible
WHEN no exact match exists THEN the system SHALL show the closest matches and note the fallback
AND the system SHALL run fully offline with no server call

## User Story 2: Save a favourite
As a user, I want to save a suggestion, so that I can find it later in this browser.
WHEN the user clicks Save on a card THEN the system SHALL store its id in localStorage
AND on reload the system SHALL restore saved favourites

## User Story 3: Export checklist
As a user, I want a text checklist for my chosen costume, so that I can build it step by step.
WHEN the user clicks Download checklist THEN the system SHALL download a .txt file with name, materials and steps

## Non-Functional Requirements
- Performance: instant generation, single file, no dependencies
- Accessibility: labelled controls, keyboard reachable, visible focus
- Security: no tracking, no network, no API keys

## Out of Scope
- Accounts, sharing, backend, image generation, payment
