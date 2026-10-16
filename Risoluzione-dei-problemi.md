# Risoluzione dei problemi

*[English](Troubleshooting)*

**La preparazione delle auto dice che il gioco non è stato trovato.**
L'app cerca Assetto Corsa Rally nelle tue librerie di Steam. Se il gioco è altrove, clicca **Scegli la cartella
del gioco…** e scegli la cartella *Assetto Corsa Rally* (quella che contiene `acr`). Altrimenti controlla che il
gioco sia installato con Steam e che sia stato avviato almeno una volta, poi riprova.

**La preparazione delle auto si ferma dopo un aggiornamento del gioco.**
Un aggiornamento può cambiare la struttura dei file del gioco; allora serve un aggiornamento anche dell'app.
Controlla gli aggiornamenti (*App → Controlla aggiornamenti*) e prepara di nuovo le auto.

**La livrea esportata non compare nel gioco.**
Una livrea nuova viene letta solo all'avvio del gioco: riavvialo. Controlla l'auto: la livrea va all'auto
selezionata nella barra in alto. Il gioco accetta al massimo 25 livree dell'utente per auto.

**Le modifiche non si vedono nel gioco.**
Nel gioco scegli un'altra livrea e torna sulla tua.

**Il banner sui vetri è grigio, o il vetro non è trasparente.**
In un banner disegnato con un altro programma, ogni pixel non del tutto trasparente copre il vetro. Sul livello
texture del banner alza **Taglio alfa** finché resta solo il banner.

**L'editor è lento.**
Dipinge su texture 4096×4096. Chiudi gli altri programmi che usano la scheda video; i pennelli molto grandi a
spruzzo o a timbro sono i più pesanti.

**Windows SmartScreen non fa partire il setup.**
Scegli *Ulteriori informazioni → Esegui comunque*: il setup non ha una firma digitale. `antivirus.txt` nella
release è una scansione Microsoft Defender di quel file, e `SHA256SUMS.txt` ti permette di verificare di avere lo
stesso file.

Altro? Apri una issue in questo repository con cosa hai fatto e cosa hai visto.
