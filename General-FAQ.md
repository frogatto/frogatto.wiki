Q: How do I run the game in a different language?

A: Frogatto automatically detects and uses the system language by default. However, you can force it to use a different language by pressing the `esc` key and selecting a different one in the languages menu there.

---

Q: Frogatto keeps walking left as soon as I start the game.

A: This has happened to a few people on Linux, and it is due to the system incorrectly recognizing an input device such as mouse as a joystick. A workaround is turn off joystick support in Frogatto. Run `frogatto --no-joystick`, and this will be saved in the preferences. Alternatively you can edit `~/.frogatto/preferences.cfg` and add the entry `"joystick": false,`. Check [anura issue #21](https://github.com/anura-engine/anura/issues/21) for updates.

---

Q: Where are my save files, saved levels, or configuration data stored?

A: On Windows, your data is in `C:\Users\«your_username_here»\AppData\Roaming\Frogatto`. On Linux, it's in `~/.frogatto`. On Mac, it's in `~/Library/Application Support/frogatto`. Save games, preferences, and edited levels get stored here.