# DoodleLike
### 0.1.0

---

## 1. Introduction

- 1.1 | Genre:
        Roguelike.
- 1.2 | Graphics:
        Top down 2D, stylized to look like doodles in a notebook.

- 1.3 | Short description:
        You are bored on a lecture. In the sudden surge of your genius, you decide to play a game, doodled on a page in your notebook. Why? To kill your great nemesis - Time.

---

## 2. Game Loop

Start

Beggining Cutscene:

├── Player is watching a lecture, then looks down and draws the main menu.

Main Menu:

├── Start a new run.

├── Continue run started earlier.

├── Edit Settings.

├── Exit the game.

Run:

├── Level:

│   ├── Enter a Room:

│   │   ├── a) Regular Room:

│   │   |   ├── Kill all the [enemies](https://github.com/JstRafau/doodle_like/wiki/Enemies#enemies).

│   │   |   ├── Collect [currencies](https://github.com/JstRafau/doodle_like/wiki/Collectibles#currencies) that may appear.

│   │   |   └── Goto another Room.

│   │   ├── b) Item Room:

│   │   |   ├── Kill all the [enemies](https://github.com/JstRafau/doodle_like/wiki/Enemies#enemies).

│   │   |   ├── Collect an [Item](https://github.com/JstRafau/doodle_like/wiki/Collectibles#items).

│   │   |   └── Goto another Room.

│   │   └── c) Boss Room:

│   │       ├── Kill all the [enemies](https://github.com/JstRafau/doodle_like/wiki/Enemies#enemies).

│   │       ├── Collect an [Item](https://github.com/JstRafau/doodle_like/wiki/Collectibles#items).

│   │       ├── Kill the [Boss](https://github.com/JstRafau/doodle_like/wiki/Enemies#bosses).

│   │       └── Goto another Level.

│   ├── Save the progress and Exit to the Main Menu.

│   └── Die, reset the progress and Exit to the Main Menu.

├── Finish by killing The Time.

Ending Cutscene:

├── PLayer looks up, to the view of an empty lecture hall and a night sky behind the window.

└── Goto Main Menu.
