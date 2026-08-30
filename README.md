
# Hermes Companion 🪽

A mobile-friendly persistent Hermes chatbot with:
- free-text AI conversation
- persistent local memory
- relationship dimensions
- moods, locations, activities, gossip
- gifts
- offerings
- hugs
- Olympus character relationships
- quiet "Sit with Hermes" mode
- day/night Olympus atmosphere
- animated Hermes status portrait
- Hermes' satchel/inventory
- timed journeys with return gifts
- surprise god interruptions
- walkable mini life sim
- Hermes’ room, kitchen/hearth, terrace, courtyard and roadside shrine
- arrow/WASD/touch movement
- inspectable room objects
- little errands and room visits
- in-world clock and day progression
- Hermes' autonomous daily routine
- wandering Hermes position
- Hestia, Apollo, Artemis and Athena appearing in rooms
- ambient daily world events
- clothing/wardrobe system
- market and coin purse
- food inventory
- room encounters that become life-sim history
- explorable world below Olympus
- village market, harbour, olive grove, roadside tavern, hill shrine and country road
- travel with or without Hermes
- forageable figs, flowers, shells, glass, stones, herbs and trinkets
- persistent travel diary
- personal bag/inventory
- return-home-at-night loop
- travel history fed back into AI Hermes
- manual step-by-step cozy cooking
- honeyed figs, bread & olives, fig plates and warm flatbread
- no cooking timers or failure
- Hermes proactively initiates little activities
- invitations can always be declined without penalty
- observable Hermes work scenes
- correspondence, routes, seals, messages and coin work
- Hermes notices you watching and blows kisses while continuing to work
- no-API-key demo mode

## Run

1. Install Node.js 18+.
2. Open a terminal in this folder.
3. Run:
   npm install
4. Copy `.env.example` to `.env`.
5. Put your OpenAI API key in `.env`.
6. Run:
   npm start
7. Open http://localhost:3000

The key is used only by the server and is not placed in the browser code.

## Model

Default: `gpt-5.6-luna` for lower-cost everyday conversation.
Change `OPENAI_MODEL` in `.env` if desired.

## Phone use

For a hosted version, deploy this Node project to a service that supports environment variables, then save the resulting site to your home screen. Do not place your API key directly in `public/index.html`.
