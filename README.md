# The *Almost* Final Countdown (React Timer Challenge)

A reflex-based timer challenge game built with React. The goal is to stop the countdown timer exactly when it is about to hit zero. Stop it too early and you get a low score; let it hit zero and you lose!

## Overview
This project was built to demonstrate intermediate React concepts, specifically focusing on handling DOM elements and escaping the normal component tree using `useRef` and React Portals.

## Recent Changes & Bug Fixes

Here is a log of the recent changes made to complete the project:

- **Portals Implementation (`ResultsModal.jsx`)**: Implemented `createPortal` to render the modal dialog outside of the main root DOM hierarchy (directly into the `<div id="modal"></div>` container). This prevents potential styling or `z-index` cascading issues.
- **Timer State Logic Fix (`TimerChallenge.jsx`)**: Addressed an infinite render loop by removing the `setTimeRemaining` state update from the main component render block and placing it inside a dedicated `handleReset` function.
- **Score Calculation (`ResultsModal.jsx`)**: Implemented dynamic score calculation. The score is now mathematically calculated based on how close the user stops the timer to the 0-second mark.
- **Millisecond Bug Fix (`TimerChallenge.jsx`)**: Fixed a bug where `timeRemaining` (in milliseconds) was being incorrectly compared against `targetTime` (in seconds).
- **Props Standardization (`ResultsModal.jsx`)**: Replaced the hardcoded `result="lost"` prop with dynamic `remainingTime`, `targetTime`, and `onReset` callback props.
- **Ref Forwarding**: Used `forwardRef` and `useImperativeHandle` to safely expose the `open()` method of the native HTML `<dialog>` element to the parent component.

## Technologies Used
- **React**: Functional Components and Hooks (`useState`, `useRef`, `forwardRef`, `useImperativeHandle`)
- **React DOM**: `createPortal`
- **Build Tool**: Vite

## How to Run Locally

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Open your browser to the local server address provided in the terminal (usually `http://localhost:5173`).
