# Installazione

*[English](Installation)*

## Requisiti

- Windows 10 o 11, 64 bit.
- Assetto Corsa Rally installato con **Steam** (l'app lo trova nelle tue librerie di Steam, o ne scegli tu la
  cartella).
- Una scheda video che fa girare il gioco basta e avanza. L'editor lavora su texture 4096×4096, la misura che usa il
  gioco; servono circa 1-2 GB di memoria video.
- Circa 800 MB su disco: 50 MB per l'app, circa 700 MB per le auto preparate.

## Installare

1. Scarica `AcrLiveryTool-<versione>-setup.exe` da [Releases](https://github.com/agastal/AcrLiveryTool-Release/releases/latest).
2. Avvialo. Installa solo per il tuo utente di Windows: non chiede diritti di amministratore.
3. Il setup non ha una firma digitale di codice, quindi Windows SmartScreen può dire "PC protetto da Windows".
   Scegli **Ulteriori informazioni → Esegui comunque**. Ogni release riporta lo SHA-256 del setup (`SHA256SUMS.txt`)
   e una scansione di Microsoft Defender di quel file (`antivirus.txt`).

## Primo avvio: preparare le auto

L'app non contiene niente del gioco. Al primo avvio mostra **Preparare le auto**: clicca **Prepara le auto dal
gioco**. Legge le 20 auto dalla tua installazione (carrozzerie, vetri, le loro livree e i template UV ufficiali) e
le tiene in `%LOCALAPPDATA%\acr-livery-tool\cars`. Ci vuole qualche minuto; la finestra mostra cosa sta facendo, poi
l'editor si apre su un'auto.

Il pannello mostra la cartella del gioco da cui legge (*Gioco: …*). Se il gioco non è nelle tue librerie di Steam,
o ne hai più di una copia, clicca **Scegli la cartella del gioco…** e scegli la cartella *Assetto Corsa Rally* (o la
cartella `acr` al suo interno). L'app se la ricorda.

Rifallo dopo un aggiornamento del gioco che cambia le auto: nell'elenco **Auto** della barra in alto scegli
**Prepara di nuovo le auto dal gioco…**.

## Disinstallare

Impostazioni di Windows → App → ACR Livery Tool → Disinstalla. Le auto preparate restano in
`%LOCALAPPDATA%\acr-livery-tool`: cancella anche quella cartella per liberare lo spazio. Le tue livree in
`Documenti\My Games\acr\Liveries` e i tuoi file di progetto non vengono mai toccati.
