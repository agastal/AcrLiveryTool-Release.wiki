# Livelli

*[English](Layers)*

La livrea è una pila di livelli, quello in alto sopra gli altri. Clicca un livello per selezionarlo, spuntalo per
mostrarlo o nasconderlo; **▲ ▼** lo spostano, **Duplica** (due fogli) ed **Elimina** (il cestino) fanno quello
che dicono.

I pulsanti sotto l'elenco sono icone: un pennello, una T, un'immagine e una griglia con un piccolo **+** aggiungono
un livello di Pittura, Testo, Immagine o Texture. Passa il mouse su un pulsante per vederne il nome.

<table><tr>
<td valign="top"><img src="https://github.com/agastal/AcrLiveryTool-Release/raw/main/media/panel-it.png" alt="La barra laterale con i pulsanti numerati" width="374"></td>
<td valign="top"><ol start="9">
<li><b>Visibile</b>: la casella mostra o nasconde il livello.</li>
<li><b>+ Pittura</b>: un livello nuovo da dipingere.</li>
<li><b>+ Testo</b>: una scritta da posare sull'auto.</li>
<li><b>+ Immagine</b>: un logo o un'immagine (PNG, JPG, SVG).</li>
<li><b>+ Texture</b>: una texture intera già disegnata sul template UV.</li>
<li><b>Sposta su · giù</b>: l'ordine dei livelli: quello in alto copre gli altri.</li>
<li><b>Duplica</b>: copia il livello selezionato.</li>
<li><b>Elimina</b>: elimina il livello selezionato (Ctrl+Z lo riporta).</li>
</ol></td>
</tr></table>

## Tipi di livello

- **+ Pittura**: un livello vuoto per pennello e gomma. **Riempi col colore del pennello** lo copre tutto (con una
  maschera, solo dove la maschera mostra).
- **+ Testo**: una scritta posata sull'auto. Scrivila nel riquadro (anche su più righe), scegli il **Font** (o
  **Carica…** un .ttf, .otf o .woff), **Grassetto**, **Corsivo**, **Colore**, **Contorno** e il suo spessore,
  **Spaziatura lettere**. **Curvatura** la piega come in Illustrator (**Arco**, **Arcata**, **Rigonfiamento**,
  **Bandiera**) e **Piega** dice quanto, da -100% a 100% (in negativo piega dall'altra parte).
- **+ Immagine**: un PNG, JPG o SVG posato sull'auto: un logo, un numero, uno sponsor. Viene proiettato sulla
  carrozzeria come un adesivo, a cavallo di pannelli e curve.
- **+ Texture**: una texture intera già disegnata sul template UV altrove (in un programma di grafica). **Taglio
  alfa** rende trasparenti i pixel meno opachi del taglio, per esempio il grigio del template rimasto in un PNG
  esportato.

Ogni auto parte con la sua **livrea del gioco**, il **template UV** (una guida: si vede sull'auto ma non viene mai
esportato) e un livello di **Pittura** vuoto.

## Posizionare immagini e testi

Con lo strumento **Sposta**, trascina sull'auto: l'immagine segue la superficie. Nelle impostazioni del livello,
**Larghezza** (in centimetri) e **Rotazione** (oppure, sull'auto, **Maiusc** + trascina per ridimensionare e
**Ctrl** + trascina per ruotare); **Anche sull'altro lato (simmetria)** la ripete speculare sull'altro
lato (una freccia punta in avanti su entrambi i fianchi); i testi restano leggibili, e **Sull'altro lato leggibile
(non speculare)** fa lo stesso per un'immagine con una scritta. **Specchia l'immagine** la capovolge.

I livelli **forma** si fanno con lo strumento **Forma**, che li modifica anche (vedi [Dipingere](Dipingere)); nelle
impostazioni del livello, **Modifica forma** attiva quello strumento sulla forma selezionata e **Vista della forma**
rimette la vista da cui è stata disegnata.

## Impostazioni del livello

- **Opacità** e **Fusione**: Normale, Moltiplica, Scherma, Sovrapponi.
- **Materiale**: **Rugosità**, **Metallo** e **Clear coat** propri del livello: una striscia opaca su un'auto
  lucida, un logo cromato.

## Maschere

**Aggiungi maschera** per nascondere parti di un livello senza cancellarle. Spunta **Dipingi la maschera**: ora il
pennello nasconde e la gomma mostra, e sull'auto le parti nascoste sono rosse. **Inverti** le scambia, **Rimuovi**
toglie la maschera. Un riempimento con una maschera è il modo più rapido per dipingere una zona pulita.

Lo strumento **Parti** (P) crea la maschera con un clic: il cofano, una portiera, un paraurti si vedono, il resto
è nascosto (vedi [Dipingere](Dipingere#strumenti)). Una maschera fatta così si ritocca con **Dipingi la maschera**
come ogni altra.

## Base coat

Sotto tutti i livelli c'è la vernice dell'auto, il **Base coat**: il suo **Colore** si vede dove la livrea è
trasparente, con **Rugosità**, **Metallo** e **Rugosità clear coat** propri. Una livrea può essere solo un base
coat: nascondi tutti i livelli e scegli il colore.

## Vetri

Scegli **Vetri** in cima alla barra laterale per dipingere il banner sui vetri (la fascia del parabrezza e, su
alcune auto, i vetri laterali o il lunotto), con gli stessi strumenti e livelli. Dove il banner è trasparente resta
il vetro. Le auto il cui template ufficiale non ha l'immagine dei vetri non hanno banner.
