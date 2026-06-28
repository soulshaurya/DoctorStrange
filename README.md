# Doctor Strange — Sling Ring AR

Hand tracking project with Doctor Strange portal effects. Show your hand to the camera and watch the Sling Ring come to life — runs fully in the browser.

### How to use:
- Clone the repo and open `index.html` with Live Server in VS Code.
- Allow camera access when the browser asks.
- Step back a little so your hands are clearly visible.

### Controls:
- **1 Hand:** A portal ring spark appears centered on your palm.
- **2 Hands:** The full Sling Ring portal opens from scratch every time.
- **Hide hands:** Effects fade out smoothly.
- **Golden Lines:** Shows the hand tracking landmarks so you know it's working.

### How it works:
Uses MediaPipe Hands to detect and track hand landmarks in real time. The portal effect videos are layered over the webcam feed using `mix-blend-mode: screen` so they blend naturally. No frameworks, no backend — just HTML, CSS and JavaScript.

### Note:
- Inspired by a Naruto hand tracking project I found on LinkedIn and thought it'd be cool to do a Doctor Strange version. Adapted the gesture logic, swapped the visuals and redesigned the whole thing around the Sling Ring. Original credit: https://lnkd.in/dZXEsrFx
