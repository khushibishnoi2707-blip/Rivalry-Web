# Rivalry Web

**Category:** Web Development

---

## Context

Rivalry Web is a browser based gaming hub for college and school students. It is being built for the Fenrir project at Ethara AI as an intern level prototype that proves the core product experience before any real engineering investment. The audience is students who want one place to play casually and compete lightly with classmates, plus organizers who run small campus events.

This milestone is a web based prototype only. It is not a finished platform, not a real game engine, and not a real time multiplayer service. Game sessions are mock data or scripted results. The deployment target is a local machine running the project in a modern desktop browser. Everything must run locally without any paid service.

---

## Project Information

| Field | Details |
|---|---|
| Category | Web Development |
| Project Type | Online Gaming Website prototype |
| Client / Brand | Rivalry Web |
| Platform / Medium | Modern desktop browser, responsive from 1024 px and up |
| Deliverable Type | Static web app plus the documented sample data sets |
| Primary Goal | Demonstrate the student and organizer flows end to end on the sample data |

---

## Main Goal

Deliver a runnable web prototype that a reviewer can open locally and walk through without writing code. The prototype must demonstrate the following experiences.

1. A student signs in, discovers games, creates or joins a private room, and views a leaderboard.
2. An organizer creates a campus event, selects eligible games, and reads a participation summary.
3. A reviewer navigates every page using only the included sample data and confirms each behaves as described.

---

## About Rivalry Web

Rivalry Web blends casual play and light competitive play in a single hub. The same product serves a quick friendly match and a ranked campus event without feeling complicated. There is no existing front end and no finished art. Free web friendly placeholder assets may be used to fill those gaps. The color palette and the typography are specified in assets.pdf.

**Brand tone:** friendly, energetic, and student focused
**Brand line:** `Play casually and compete lightly with your campus`

---

## Requirements

The developer will build a multi page web app that loads the sample data sets documented in assets.pdf and renders the screens and flows below. Every requirement is testable.

### Core Functionality

1. Mock sign in that reads accounts from the users data set and supports three roles, which are student, organizer, and reviewer.
2. A persistent top navigation that links Home, Games, Rooms, Events, Leaderboard, and Profile.
3. All dynamic content is driven by the sample data sets. No values are hard coded into the page markup.
4. The app reads optional display settings, such as app name and default role, from the values documented in assets.pdf, and falls back to safe defaults when a setting is missing.

### Game Discovery

1. Load the games data set and render a card for each game.
2. Each card shows title, genre, recommended player count, and a casual or ranked tag.
3. Provide a filter by genre and a filter by casual or ranked.

### Rooms

1. A student can create a private room for a chosen game and receive a generated room code.
2. A student can join a room by entering a known room code such as RM4821.
3. A room list and a room details view are seeded from the rooms data set.
4. Room status is one of open, full, or closed.

### Events

1. An organizer can create an event with a title, description, time window, and a set of eligible games.
2. An events list and an event details view are seeded from the events data set.
3. The event details view shows a participation summary computed from the matches data set, including matches played and top players.

### Leaderboard and Profile

1. Compute a leaderboard from the matches data set, ranked by total points with wins as the tie breaker.
2. The leaderboard view agrees with the computed leaderboard shown in assets.pdf.
3. The profile view shows the signed in user, the role, and a short match summary.

> Rule for this section: every requirement must be observable on screen. Replace fuzzy words with concrete checks such as a visible room code, a filtered list, or a ranked table.

---

## Technical Requirements

| Setting | Value |
|---|---|
| Framework | Plain HTML, CSS, and vanilla JavaScript. React with Vite is an optional alternative |
| Language | HTML, CSS, JavaScript |
| Platform / Target | Modern desktop browser, responsive from 1024 px and up |
| Storage | The documented sample data sets plus browser local storage for the mock session |
| Browser support | Chrome, Edge, and Firefox, latest versions |
| Local run | One documented start command, for example a local static server on port 8000 |
| Code quality | Every function name states its purpose, files are grouped by feature, and non obvious logic carries a comment |

### Allowed Tech Stack

1. HTML, CSS, and vanilla JavaScript with no build step.
2. React with Vite if a framework is preferred, kept to one install and one start command.
3. A small data loading helper if needed.

### Not Allowed

1. Paid services or paid hosting of any kind.
2. A real backend server, a database, or real authentication.
3. Real time networking or real multiplayer sessions.
4. Real game engines or real game logic.

---

## Data Model

All entities are plain rows in the sample data. Relationships are derived in the app from shared id fields. Full schemas with example rows are documented in assets.pdf.

| Entity | Data Set | Key Fields |
|---|---|---|
| User | users | user_id, username, display_name, role, campus |
| Game | games | game_id, title, genre, recommended_players, mode_tag |
| Room | rooms | room_id, room_code, game_id, host_user_id, status |
| Event | events | event_id, title, time window, eligible_games, organizer_id |
| Match | matches | match_id, game_id, event_id, player_id, result, points |
| Leaderboard | computed | player_id, total_points, wins, matches_played |

---

## Scope Boundaries

### Do

1. Build a complete, navigable prototype that runs locally.
2. Use free placeholder assets where art is needed.
3. Use the sample data sets documented in assets.pdf.
4. Treat all game results as mock data.

### Do Not

1. Do not build real multiplayer or real time features.
2. Do not add payments, ads, or in app purchases.
3. Do not add a backend, a database, or cloud saves.
4. Do not require any paid account or paid service.

---

## How A Reviewer Will Check

A reviewer runs the project locally and walks through every flow using only the sample data. Each step must work without errors.

1. Setup. Follow the README, start the local server, open the app. The home page loads.
2. Sign in. Log in with a sample user from the users data set and reach Home as that role.
3. Discovery. Open Games, see the full catalog with all card fields, and confirm filtering works.
4. Create room. Create a private room for a game and receive a room code.
5. Join room. Join a room with a known room code and see room details.
6. Events. Log in as an organizer, create an event with a time window and eligible games, and find it in the list.
7. Event summary. Open an event and see matches played and top players.
8. Leaderboard. Open Leaderboard and see players ranked by points, matching the computed leaderboard in assets.pdf.
9. Profile. Open Profile and see the signed in user and a match summary.
10. Stability. Move across all pages with no crash and no missing data.

---

## Quality Control Checklist

1. All text is spelled correctly and uses the plain text style rules for this project.
2. The dash character is not used between words or numbers, and contractions are expanded.
3. The plain text files overview.txt, scope_of_work.txt, and rubrics.txt contain no Markdown bold or italic markers.
4. All sample data sets load and ids line up across the data sets.
5. Every page renders without console errors and without missing assets.
6. Files sit in the exact required folder structure.

---

## Acceptance Checklist

The delivery is complete only if every item passes.

1. The submission folder is named in first_last format and contains exactly the six required files.
2. The student flow works from sign in through leaderboard.
3. The organizer flow works from event creation through summary.
4. The leaderboard agrees with the computed leaderboard in assets.pdf.
5. The app runs locally with one documented command and no paid service.
6. The repository is public.

---

## Evaluation Criteria

1. Flow completeness. Both the student and organizer flows work end to end.
2. Data integrity. Ids are consistent across users, games, rooms, events, and matches.
3. Reviewability. A reviewer can verify every page from the sample data alone.
4. Style compliance. Plain text, no dash characters between words or numbers, expanded contractions.
5. Code clarity. Readable, commented, and organized into sensible folders.

---

## Deliverables

| # | Item | Format | Notes |
|---|---|---|---|
| 1 | overview.txt | txt | Short summary of the product and the prototype |
| 2 | scope_of_work.txt | txt | In scope, out of scope, and feature list |
| 3 | assets.pdf | pdf | Structured asset description, sample data sets, palette, and typography |
| 4 | reference_image.png | png | Static home screen reference layout |
| 5 | instructions.md | md | This product requirements document |
| 6 | rubrics.txt | txt | Pass or fail evaluation rubric |

### Folder Structure

```
khushi/
  overview.txt
  scope_of_work.txt
  assets.pdf
  reference_image.png
  instructions.md
  rubrics.txt
```

The sample data sets, the color palette, and the visual direction are documented inside assets.pdf, so the developer can build the prototype from these six files alone.

---

## Final Goal

Success looks like a reviewer opening the project on a laptop, signing in as a student, browsing games, spinning up a private room, joining a room by code, and watching a leaderboard come to life from the sample data, then signing in as an organizer and reading a complete event summary. The reviewer should come away understanding exactly what Rivalry Web is and confident that the full product is worth building, all from a small prototype that runs locally with no paid service.
