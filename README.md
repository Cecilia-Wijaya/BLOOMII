# Bloomii 🌸

A wellbeing web app to help users track their body and mind. Built as a Web Programming mini project.

## Features
- Register and login (passwords hashed with bcrypt)
- BMI tracker with history
- Mood journal and mood calendar
- Body shape quiz with history
- Wellbeing articles
- User profile with a complete health report

## Tech Stack
HTML, CSS, JavaScript, Node.js (HTTP server), bcrypt. Data is stored in JSON files.

## How to Run
```bash
npm install
node server.js
```
Then open http://localhost:3000 in your browser.

## Project Structure
- `features/` : one folder per feature (login, dashboard, bmi, mood, quiz, profile, blog)
- `data/` : JSON data storage
- `server.js` : Node.js server and API endpoints
