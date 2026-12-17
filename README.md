# DODGE THIS!

Version 36 of the photo-collage arcade game for desktop and mobile.

## Play locally

Run `python3 -m http.server 8000 --directory dist` and open http://localhost:8000 in a browser. The static game needs no package installation.

## Build the standalone game

Run `python3 pack_game.py Dodge-This-Portable.html` to refresh the mobile cache manifest and generate the self-contained offline edition. Serve the contents of `dist/` to host the web version.
