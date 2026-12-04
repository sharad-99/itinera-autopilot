# Itinera Autopilot: Agentic Holiday Itinerary Re-planner

MAAO capstone (IIM Lucknow), Track A working prototype.

A multi-agent system for an online travel agency's holiday-package desk. Watcher agents detect disruptions, a constraint engine finds conflicts, a re-planner repairs them, and a policy gate decides what the agents may do on their own and what goes to a human travel agent.

**Live demo:** open `index.html`, or visit the GitHub Pages URL for this repo.

## Features
1. Day-wise live timeline of a booked Goa 3N/4D package
2. Five watcher agents: Flight, Weather, Availability, Traffic, Price
3. One-click disruption scenarios plus manual signal controls
4. Constraint engine with 7 feasibility checks
5. Re-planner search: shift → move → swap → drop
6. Preference-aware scoring (interests, pace, party size)
7. Decision rights: suggest-only / bounded / full autonomy, ₹ limit, non-refundable rule
8. Human travel-agent console with approve/reject and a decision brief
9. Before → after diff with cost change and refund loss
10. Supplier action queue (sandbox; nothing is sent)
11. Concierge agent (LLM + 6 tools) through the same policy gate
12. Multilingual traveller update, audit log, KPIs, undo, prompt-transparency panel

## Demo
Click **Festive chaos (all)** → **Run agents**. Four conflicts are found, two are fixed automatically and two are escalated. Approve or reject them in the human console.

## LLM features
The Concierge, Comms and Brief agents call Claude through the claude.ai artifact runtime. When the page runs outside claude.ai (e.g. GitHub Pages), those three run in labelled template mode and the concierge chat is disabled. All deterministic agents (watchers, constraint engine, re-planner, policy gate) work everywhere.

## Data and AI disclosure
All activities, prices, hours and travel times are illustrative sandbox data. "Agent minutes saved" assumes 15 minutes of manual desk work per automated change. The full LLM prompts are in the page's "Prompts & system instructions" panel. The code was built with help from Claude.
