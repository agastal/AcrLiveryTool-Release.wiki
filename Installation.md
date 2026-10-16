# Installation

*[Italiano](Installazione)*

## Requirements

- Windows 10 or 11, 64-bit.
- Assetto Corsa Rally installed through **Steam** (the app finds it in your Steam libraries, or you choose its
  folder).
- A graphics card that runs the game is more than enough. The editor works on 4096×4096 textures, the size the
  game uses; it needs about 1-2 GB of video memory.
- About 800 MB of disk space: 50 MB for the app, about 700 MB for the prepared cars.

## Install

1. Download `AcrLiveryTool-<version>-setup.exe` from [Releases](https://github.com/agastal/AcrLiveryTool-Release/releases/latest).
2. Run it. It installs for your Windows user only: no administrator rights are asked.
3. The setup is not code-signed, so Windows SmartScreen may show "Windows protected your PC". Choose
   **More info → Run anyway**. Each release lists the setup's SHA-256 (`SHA256SUMS.txt`) and a Microsoft Defender
   scan of that exact file (`antivirus.txt`).

## First start: preparing the cars

The app ships no part of the game. On first start it shows **Preparing the cars**: click **Prepare the cars from
the game**. It reads the 18 cars from your installation (bodies, windows, their own liveries and the official UV
templates) and keeps them in `%LOCALAPPDATA%\acr-livery-tool\cars`. It takes a few minutes; the window shows what
it is doing, then the editor opens on a car.

The panel shows the game folder it reads from (*Game: …*). If the game is not in your Steam libraries, or you have
more than one copy, click **Choose the game folder…** and pick the *Assetto Corsa Rally* folder (or the `acr`
folder inside it). The app remembers it.

Do it again after a game update that changes the cars: in the **Car** list of the top bar, choose **Prepare the
cars again from the game…**.

## Uninstall

Windows Settings → Apps → ACR Livery Tool → Uninstall. The prepared cars stay in
`%LOCALAPPDATA%\acr-livery-tool`: delete that folder too to free the space. Your liveries in
`Documents\My Games\acr\Liveries` and your project files are never touched.
