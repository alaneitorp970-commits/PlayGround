# HUSS HUSS HUSS: EL PUEBLO

A lightweight, Spanish-language top-down horror-adventure game that runs directly in a modern browser (including Android browsers). The world is drawn with a small HTML canvas, with no external game engine or asset downloads required.

## Play

Open `index.html` in a modern browser, or serve the project folder over HTTP:

```sh
python3 -m http.server 3002
```

Then visit `http://localhost:3002`.

- **Desktop:** WASD / arrow keys to move, Shift or Space to run, E to interact or hide, I for inventory, Esc to pause.
- **Touch:** left virtual joystick; buttons on the right for run, interact, hide and inventory.
- Use the sound button in the top bar to enable the synthesized Huss announcement and ambient sound.
- Progress is saved in browser local storage.

## Chapters

Seven playable chapters take you from the village square to the final escape. Collectible items, villagers, hiding spots, Huss pursuit, a timed chase, lives, stamina, and three final choices are included.

## Notes

This is a browser game project, not a Godot project; this workspace does not include Godot or Android build tooling. No APK is included. The project has been checked in Chromium and is designed to be small and responsive for mid-range Android devices.
