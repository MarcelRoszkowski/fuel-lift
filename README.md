# Fuel & Lift

A simple calorie and gym tracker for my phone. It installs to the home screen and works offline.

## Features
- **Nutrition:** daily calories and macros against goals, meals split by breakfast/lunch/dinner/snacks, saved recipes for one-tap logging.
- **Gym:** my own workout templates; logs kg and reps for every set and shows what I lifted last time.
- **Weight:** daily body weight with a 7-day average and a 90-day chart.
- **Progress:** calories eaten vs. calories burned (from my Garmin) and net daily calories.
- **Data:** backup and restore, and a text summary I can paste into an AI assistant for feedback.

## Tech
Plain HTML, CSS and JavaScript in one file, with no framework and no build step. It is a Progressive Web App: a web app manifest plus a service worker that caches the app for offline use. Data stays in the browser's local storage on the device.

## Run it
Hosted with GitHub Pages. Open the Pages link in Chrome on Android and choose **Install app**.
