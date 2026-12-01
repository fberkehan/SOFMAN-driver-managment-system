# SOFMAN-driver-managment-system

A front-end prototype of a driver activity logger that records timestamps for loading, driving and breaks.

## Overview

A single page where a driver enters a name and vehicle plate, then presses buttons to start and finish loading/unloading, driving and a break. Each action shows a timestamp banner and appends a time range to a hidden field. It runs entirely in the browser; there is no backend, database or GPS integration in this repository.

## Features

- Driver name and vehicle plate inputs (the first action stays disabled until both are filled).
- Start/finish buttons for loading/unloading, driving and a single break per day.
- Live clock and timestamp notices for each action.
- Fields for start and end position and a free-text comment on the trip.
- Time ranges recorded in a hidden form field; dark mode via Halfmoon.

## Tech stack

- HTML, JavaScript, jQuery
- Halfmoon CSS framework (CDN)

## Getting started

Open `index.html` in a browser. An internet connection is needed for the CDN-hosted libraries. Data is not stored anywhere; reloading the page resets it.

## Project structure

```
index.html     Page markup
main.js        Button workflow, timestamps, input validation
LOGOSOFO.png   Logo image used in the header
```

## Notes

This is an early project from 2023, kept here for reference. The earlier README described real-time GPS tracking and EU working-time compliance; those were goals and are not implemented in this code.
