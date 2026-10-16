# Privacy

*[Italiano](Privacy-it)*

ACR Livery Tool asks for no account, e-mail or password, and sends nothing about you or your PC anywhere.

## What it connects to

- **GitHub, this repository**: to see whether there is a newer version (at start and once a day, unless switched
  off in the *App* menu) and to download it when you ask.
- **GitHub, [WorkingRobot/OodleUE](https://github.com/WorkingRobot/OodleUE)**: once, while preparing the cars, to
  download the decompression library the game's files need. It is kept in `%LOCALAPPDATA%\acr-livery-tool`.

The ACRK Challenge links (*App* menu, after an export) only open that page in your browser when you click them.

## What it reads and writes

- It reads the game's files where Steam installed them, or in the folder you choose, to prepare the cars, and
  keeps the result in `%LOCALAPPDATA%\acr-livery-tool\cars` on your PC.
- It keeps its settings (language, last car, the game folder you chose, the window's place and size) in
  `%APPDATA%\com.acrliverytool.app` and `%LOCALAPPDATA%\com.acrliverytool.app`.
- It writes only there, into `Documents\My Games\acr\Liveries\` when you export, and to the project files you save.
- Nothing of the game is shipped with the app or sent anywhere.
