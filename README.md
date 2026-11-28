# Zombie Defense

Build barricades and fight zombies in a browser canvas game. The repository contains plain HTML, CSS and JavaScript, ready to serve as-is.

## Run locally

With Git and Python 3 installed, open a terminal and run:

```sh
git clone https://github.com/sealbaby/zombie_game.git
cd zombie_game
python3 -m http.server 8000 --bind 127.0.0.1
```

On Windows, use `py -3 -m http.server 8000 --bind 127.0.0.1` for the last command. If you already have the files, run just the server command from the folder containing `index.html`.

Open [http://127.0.0.1:8000/](http://127.0.0.1:8000/) in a desktop browser. The game starts immediately. Press **H** to toggle the controls panel. Leave the terminal open while playing and press **Ctrl+C** there to stop the server. If port 8000 is busy, use 8001 in both the command and the address.

## Controls

| Action | Control |
| --- | --- |
| Move left or right | A / D or left / right arrow |
| Jump from the ground or climb a ladder | W or up arrow |
| Descend a ladder | S or down arrow |
| Use the jetpack | Hold J |
| Float for 30 seconds | Y |
| Swing sword / fire laser | V / Space |
| Throw bomb / fire upward scatter shot | B / K |
| Select a structure | 1 wall, 2 door, 3 ladder, 4 sky, 5 chair, 6 sofa, 7 bed |
| Place the selected structure | Point at a valid grid cell and click |
| Open or close a door | Point at the door and press E |
| Restart after game over | R |

The in-game help also lists glass and window. The current keyboard handler only binds build keys 1 through 7.

## Project layout

`index.html` loads `style.css` and five classic scripts in order: `physics.js`, `entities.js`, `input.js`, `render.js`, then `game.js`. Keep these files together when serving the game. The last script starts the game loop.

[`snake.html`](http://127.0.0.1:8000/snake.html) is a separate, self-contained Snake game served by the same command.
