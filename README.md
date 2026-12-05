# The Shogun of the Iron Banner: Fort Kugane

A top-down action RPG built with Python and Pygame.

Japan has fallen and the Iron Shogunate rules with fear. You are Akira, the last shadow of a revolutionary group.

## Objectives

- Infiltrate Castle Kugane
- Read the Shogunate's secret files on floor 2
- Defeat Raizen and his generals

## Controls

| Key | Action |
| --- | --- |
| Arrow keys | Move / navigate the menu |
| Enter | Select / confirm |
| Space | Katana attack |
| F | Throw shuriken |
| E | Talk, read, enter a password, advance dialogue |
| Esc | Pause / resume, close the password box, leave credits |

**Tip:** a katana strike from behind an enemy kills it instantly.

## Run with Docker

The game runs on a virtual display inside the container, and you play it in your web browser. There is no sound.

You need [Docker](https://docs.docker.com/get-docker/).

```bash
git clone https://github.com/SamuelBishop123/ARPG.git
cd ARPG
docker compose up --build
```

Then open <http://localhost:6080/vnc.html?autoconnect=true&resize=scale> and click inside the game to give it keyboard focus.

Stop it with `Ctrl+C`, then `docker compose down`.

Without Compose:

```bash
docker build -t arpg .
docker run --rm --init -p 127.0.0.1:6080:6080 arpg
```

The VNC session has no password, so the port is bound to your own machine only. Do not expose it to a network.

## Run without Docker

You need Python 3.

```bash
pip install pygame pytmx
python main.py
```

Run the command from the project root, since asset paths are relative.

On Linux (or any case-sensitive file system), first create these aliases:

```bash
ln -s Maps maps
ln -s Floor1.tmx Maps/floor1.tmx
ln -s Floor2.tmx Maps/floor2.tmx
ln -s Scroll.png Asset/Docs/scroll.png
ln -s Letter.png Asset/Docs/letter.png
```

## Project structure

```
main.py        Game loop, menus and game states
config.py      Window size, frame rate and player speed
entities/      Player, NPC and enemy classes
weapons/       Katana, shuriken and readable documents
systems/       Cutscene dialogue
world/         Tiled map loader
Maps/          Tiled maps (.tmx) and tilesets (.tsx)
Asset/         Sprites, tilesets and font
```

## Known issues

- **R** does nothing on the defeat screen. Close the game and start it again (with Docker: `docker compose restart`).
- **R** on the victory screen closes the game instead of restarting it in place. With Docker it relaunches automatically.
- NPCs are not refreshed when you walk through a map transition.

## Credits

- Developed and programmed by [Samuel Bishop](https://github.com/SamuelBishop123)
- Game assets: Ninja Adventure Asset Pack by pixel-boy
- Special thanks: ChatGPT and Swarnabja Dutta ([Thegecko-codes](https://github.com/Thegecko-codes))
