# Privacy

*[English](Privacy)*

ACR Livery Tool non chiede account, e-mail o password, e non invia niente che riguardi te o il tuo PC.

## A cosa si collega

- **GitHub, questo repository**: per sapere se c'è una versione nuova (all'avvio e una volta al giorno, a meno di
  spegnerlo dal menu *App*) e per scaricarla quando lo chiedi.
- **GitHub, [WorkingRobot/OodleUE](https://github.com/WorkingRobot/OodleUE)**: una volta, durante la preparazione
  delle auto, per scaricare la libreria di decompressione che serve a leggere i file del gioco. Viene tenuta in
  `%LOCALAPPDATA%\acr-livery-tool`.

I collegamenti ad ACRK Challenge (menu *App*, dopo un'esportazione) aprono quella pagina nel browser solo quando ci
clicchi.

## Cosa legge e cosa scrive

- Legge i file del gioco dove li ha installati Steam, o nella cartella che scegli, per preparare le auto, e tiene
  il risultato in `%LOCALAPPDATA%\acr-livery-tool\cars` sul tuo PC.
- Tiene le sue impostazioni (lingua, ultima auto, la cartella del gioco che hai scelto, posizione e dimensione della
  finestra) in `%APPDATA%\com.acrliverytool.app` e `%LOCALAPPDATA%\com.acrliverytool.app`.
- Scrive solo lì, in `Documenti\My Games\acr\Liveries\` quando esporti, e nei file di progetto che salvi.
- Niente del gioco è incluso nell'app né viene inviato da qualche parte.
