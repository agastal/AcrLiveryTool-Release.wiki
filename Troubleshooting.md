# Troubleshooting

*[Italiano](Risoluzione-dei-problemi)*

**Preparing the cars says the game was not found.**
The app looks for Assetto Corsa Rally in your Steam libraries. If the game is somewhere else, click **Choose the
game folder…** and pick the *Assetto Corsa Rally* folder (the one with `acr` inside). Otherwise make sure the game
is installed through Steam and has been started at least once, then try again.

**Preparing the cars stopped after a game update.**
An update can change how the game's files are laid out; the app then needs an update of its own. Check for updates
(*App → Check for updates*) and prepare the cars again.

**My exported livery does not appear in the game.**
A new livery is read only when the game starts: restart it. Check the car: the livery goes to the car selected in
the top bar. The game takes at most 25 user liveries per car.

**My changes do not show in the game.**
Choose another livery in the game and come back to yours.

**The window banner is grey, or the glass is not clear.**
In a banner drawn in another program, every pixel that is not fully clear covers the glass. On the banner's
texture layer, raise **Alpha cut** until only the banner remains.

**The editor is slow.**
It paints on 4096×4096 textures. Close other programs that use the graphics card; very large brushes with spray or
stamps are the heaviest.

**Windows SmartScreen does not let the setup run.**
Choose *More info → Run anyway*: the setup is not code-signed. `antivirus.txt` in the release is a Microsoft
Defender scan of that exact file, and `SHA256SUMS.txt` lets you check you have the same file.

Something else? Open an issue on this repository with what you did and what you saw.
