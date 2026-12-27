# La3eb — Football Platform Demo

A standalone, offline portfolio demonstration based on the scope of Ibrahim Adel's private project. The demo is newly implemented and uses fictional data; it is not a copy of the production repository.

## Try the demo

Open `index.html` in a modern browser. No dependencies, keys or accounts are needed.

## Demonstrated workflow

Browse fictional pitches, select date/type and book a slot, reject duplicate reservations, cancel a booking, view simulated owner dashboard and mock team join requests.

## Original project stack

React, TypeScript, Vite and Supabase.

## Demo architecture

```mermaid
flowchart LR
  UI[Browser interface] --> State[In-memory state]
  State --> Rules[Demo workflow rules]
  Rules --> UI
```

## Scope and privacy

Production role authorization, payments, team/league services and Supabase integration are not implemented in this standalone demo. No confidential configuration, Git history, customer data or production credentials are included. Refreshing the page resets the demo.
