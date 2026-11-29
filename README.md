# Focus & Task Tracker

## Overview
Focus & Task Tracker is a browser-based productivity web application built with HTML, CSS, and vanilla JavaScript. It combines a countdown timer (supporting 25-minute focus intervals and 5-minute break intervals) with a task checklist, completion progress bar, and `localStorage` persistence so tasks remain saved across page refreshes.

## Development Process & Timeline
- **Interface & Styling:** Created a responsive dark-mode card layout using CSS custom properties for clear visual separation between timer controls, task entry, and progress tracking.
- **Timer & State Logic:** Built start, pause, reset, and mode-switching controls using `setInterval` and formatted remaining seconds into `MM:SS`.
- **Task Persistence & Progress:** Implemented adding, toggling, and deleting tasks with automatic completion percentage updates and `localStorage` saving/loading.

## Bugs Fixed & Challenges
- **Overlapping Timer Intervals:** Clicking **Start** repeatedly could create multiple active `setInterval` loops that sped up countdown updates. Fixed by clearing any existing interval in a `stopTimer()` helper before starting a new timer.
- **Mode Switch State Reset:** Switching between focus and break modes while a session was running could leave mismatched time values. Fixed by stopping active intervals and resetting `remainingSeconds` to match the selected mode.
- **Empty Task List Percentage (`NaN%`):** Computing completion percentage with zero tasks initially caused division by zero. Added a guard returning `0%` when no tasks are present.

## Visual & Demo Walkthrough
### Application Screenshot
![Focus and Task Tracker Interface](./screenshot.png)

### Video Walkthrough (1+ Minute with Voice-Over)
Watch the demo walkthrough here: [Project Demo Video](https://drive.google.com/file/d/1rbfAvVQzQeNuX3zTgmRK4hNob0ztyogM/view?usp=sharing)

