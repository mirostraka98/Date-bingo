# Date Bingo - Design

## Overview
A playful single-page web app for couples. Tap "Spin" to randomly pick a date idea from your pool. Slot-machine animation + confetti on landing. Track what you've done so you don't repeat.

## Tech
- Plain HTML + CSS + JavaScript (no frameworks, no build step)
- Single `index.html` file
- Data persisted in `localStorage`
- Mobile-first, works in any browser

## UI Layout (mobile-first)

### Top
- App title "Date Bingo" with playful icon

### Middle - The Spinner
- Large display area showing current/last picked idea
- Big "Spin!" button below
- Slot-machine animation: text cycles through ideas, slows down, lands on one
- Confetti burst on landing
- "We did it!" button appears after landing to mark as done

### Bottom - Two Tabs

**Ideas tab:**
- Scrollable list of all available ideas
- Each idea has a delete (x) button
- Input field + add button at top for custom ideas
- Pre-loaded with ~30 date ideas

**History tab:**
- Completed dates listed newest first
- Each entry: idea name + date completed
- Option to move an idea back to the active pool

## Color Palette
Warm, playful - coral/pink accents, dark background, white text.

## Data Model
```
localStorage keys:
- "dateBingo_ideas" → Array of { id, text }
- "dateBingo_history" → Array of { id, text, completedDate }
```

## Pre-loaded Ideas (~30)
Mix of categories (not shown to user, just for variety):
- Outdoor: picnic, hiking, bike ride, stargazing, beach day, farmers market
- Foodie: cook a new recipe together, food truck crawl, bake dessert, sushi night, breakfast for dinner
- Adventure: escape room, road trip, try a new sport, karaoke, bowling
- Cozy: movie marathon, build a fort, board game night, puzzle night, spa day at home
- Creative: paint night, pottery class, learn a dance, photo walk, write love letters
- Out & about: museum visit, bookstore date, thrift shopping, comedy show, live music
