# Swarm Survivor

Top-down survival game: you only move, the ship fires by itself. Collect gems, level up, outlast the swarm. Single HTML file.

**Play:** https://basimibrahim-git.github.io/swarm-survivor/

Plain HTML canvas and JavaScript in a single `index.html` file. No dependencies, no build step, no assets.

## How to play

- **Move** with the mouse, touch, WASD or the arrow keys.
- The ship fires automatically at the nearest enemy.
- Enemies drop green gems. Collect them to level up: each level fires faster, and every third level adds a barrel.
- Orange enemies are slower, take 4 hits and drop bigger gems.
- You have 5 health. A hit gives one second of protection.
- The swarm grows faster and thicker over time. Score is the number of kills.

The best score is saved in the browser's local storage. Sound starts after the first click or key press.

## Run locally

Download `index.html` and open it in any modern browser.

## License

[MIT](LICENSE)
