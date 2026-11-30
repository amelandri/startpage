# Startpage

Pagina iniziale personale per il browser, senza dipendenze, build o server. Basta aprire [index.html](index.html) nel browser o impostarlo come pagina iniziale / nuova scheda; gli altri file ([style.css](style.css), [icons.js](icons.js), [app.js](app.js)) devono stare nella stessa cartella.

L'interfaccia principale è disponibile in italiano, inglese, francese, tedesco e spagnolo; di default segue la lingua del browser. Le preferenze sono sempre in inglese.

## Cosa mostra

- **Data di oggi** in grande, in formato esteso (es. "lunedì 24 novembre 2026").
- **Grafico del sole**: la curva dell'elevazione solare nella giornata, con orari di alba e tramonto e un pallino sulla posizione attuale. Calcolata localmente, senza rete, per la località scelta nelle preferenze.
- **Orologio analogico** con lancetta dei secondi a movimento continuo.
- **Due calendari**: mese corrente e successivo (le frecce ‹ e ›, dentro i box ai lati esterni dei due mesi e a metà altezza, scorrono di un mese, il pallino nel colore di oggi, tra i due mesi alla stessa altezza delle frecce (sotto i calendari sugli schermi stretti), compare quando ci si sposta e torna al mese corrente; ricaricando la pagina si riparte dal mese corrente), sempre su sei settimane così hanno tutti la stessa altezza, con weekend, giorni passati, oggi evidenziato e festività nazionali italiane (Pasqua e Pasquetta comprese) elencate sotto ogni mese. Le festività sono sempre quelle italiane, con il nome tradotto nella lingua scelta. I marcatori della linea dell'anno compaiono anche qui, nel loro colore: un pallino sotto il numero per i giorni singoli (un piccolo rombo per le milestone), una linea sotto i numeri per i periodi (i periodi che si sovrappongono a un altro hanno linee più sottili, una sotto l'altra). Passando il mouse su pallino o linea compare lo stesso riquadro della linea dell'anno, per i periodi con le due date (es. `18/12–22/12 Fiera`, "oggi" se in corso).
- **Campi di ricerca** configurabili, ognuno con una scorciatoia da tastiera. Non hanno un titolo: dentro il campo ci sono l'icona del motore (scelta come per i collegamenti, con la lente come ripiego) e il testo "Cerca su …".
- **Collegamenti rapidi** con icone monocromatiche nel colore del tema. In automatico:
  1. se l'indirizzo è di un servizio noto (Gmail, Drive, GitHub, Mastodon, YouTube, Teams, … circa 80) si usa la sua icona di marchio, inclusa nella pagina;
  2. altrimenti la favicon del sito resa monocromatica, scaricata da [icon.horse](https://icon.horse) e conservata nel browser per 30 giorni;
  3. se manca anche quella (sito senza icona o pagina senza rete), un'icona generica scelta in base a nome o indirizzo.

  Nelle preferenze si può scegliere l'icona di ogni collegamento e di ogni motore di ricerca. Le icone sono di [Tabler Icons](https://tabler.io/icons) (licenza MIT).
- **Linea dell'anno** in fondo, a tutta larghezza (con un pallino grigio alla fine e, nella vista di tutto l'anno, anche all'inizio): pallino sulla posizione di oggi, rombi all'inizio di ogni mese e marcatori personali (giorni singoli come spilli, con un rombo al posto del pallino per le milestone; periodi come parentesi graffe con descrizione). Passando il mouse su uno spillo compare subito sopra di esso un riquadro come `08/12 Compleanno`: data e nome; per oggi aggiunge "oggi", per le date passate quanti giorni fa. I periodi troppo brevi per una parentesi leggibile (meno di 40 px, quindi dipende dallo zoom) hanno al posto della parentesi uno spillo rivolto verso il basso al centro del periodo; tratto colorato e descrizione restano uguali. I periodi non hanno tooltip: la descrizione è già scritta sotto. Se due periodi si sovrappongono, o sono così vicini che le descrizioni si toccherebbero, il secondo scende di un livello.
  La linea mostra l'anno del primo calendario: se con i pulsanti dei calendari si passa a un altro anno, anche la linea passa a quell'anno, con l'anno scritto sopra e senza pallino di oggi. La vista ingrandita invece parte sempre da oggi.
  Il pulsante **+** a destra della linea aggiunge un evento: apre le preferenze con una nuova riga già pronta nella sezione Markers e il cursore sulla data; l'evento si salva con Save.
  Cliccando il pallino di oggi la linea si ingrandisce e mostra i 40 giorni da oggi (oggi compreso, all'estremo sinistro), anche oltre la fine dell'anno, con un rombo al 1° gennaio (spilli e periodi già passati o oltre i 40 giorni spariscono, quelli in corso partono da oggi, quelli che finiscono dopo arrivano al bordo destro). Sotto la linea compaiono le tacche dei giorni con il numero del giorno del mese: tutti se c'è spazio, altrimenti uno ogni 2, 5 o 10, con il giorno 1 di ogni mese sempre indicato. I fine settimana sono evidenziati da una fascia di sfondo con i numeri in grassetto (visibile anche quando i numeri sono diradati), le festività sono colorate. Un altro clic torna all'anno intero. Il pallino si attiva anche da tastiera (Tab, poi Invio o Spazio).
- **Favicon** che mostra il giorno del mese, come un foglio di calendario.

## Preferenze

Il pulsante a ingranaggio in basso a destra apre le preferenze:

| Sezione | Cosa si imposta |
| --- | --- |
| Language | Automatic (lingua del browser), Italiano, English, Français, Deutsch, Español |
| Theme | System, Light o Dark (anteprima immediata) |
| Year line | Vista della linea dell'anno all'apertura della pagina: Whole year (predefinita) o Next 40 days; il clic sul pallino di oggi alterna comunque le due viste |
| Location | Nome, latitudine e longitudine per alba e tramonto (predefinita: Roma). "Find" (o Invio nel nome) trova le coordinate della località tramite il servizio di geocodifica di [Open-Meteo](https://open-meteo.com/); se si cambia il nome e si salva senza cercare, la ricerca parte da sola. Serve la rete solo per la ricerca |
| Search | Motore predefinito (DuckDuckGo, Google, Wikipedia, YouTube, DeepL, …) o indirizzo personalizzato con `%s` al posto del testo; icona (stessa griglia dei collegamenti); etichetta; tasto scorciatoia |
| Links | Icona, etichetta e indirizzo, con riordino e rimozione (predefiniti: Gmail, Outlook, Drive, Mastodon). Cliccando l'icona si apre una griglia filtrabile: "Automatic", "Site icon" (favicon) o una delle icone di marchio e generiche |
| Markers | Data di inizio, data di fine facoltativa, nome, colore, ripetizione ogni anno (anche per periodi a cavallo di capodanno), Milestone (solo per i giorni singoli: rombo al posto del pallino) |

Le preferenze sono salvate nel `localStorage` del browser con la chiave `startpage-settings` (le favicon in `startpage-favicons`): restano su quel browser e quel dispositivo. "Restore defaults" torna alla configurazione iniziale.

Per portarle su un altro browser o tenerne una copia:
- **Export** scarica le preferenze salvate in un file `startpage-settings-AAAA-MM-GG.json`;
- **Import…** carica un file esportato nella finestra: i valori mancanti o non validi prendono quelli predefiniti, e le preferenze diventano effettive solo premendo Save (con la solita validazione). Cancel le scarta.

## Scorciatoie da tastiera

- All'apertura il cursore è già nel primo campo di ricerca.
- Il tasto assegnato a un motore (predefiniti: `d` DuckDuckGo, `w` Wikipedia) porta al relativo campo, quando non si sta già scrivendo.
- `Esc` esce dal campo di ricerca o chiude le preferenze senza salvare.

## Personalizzazioni nel codice

Alcune impostazioni non sono nelle preferenze e si cambiano direttamente nel codice, in [app.js](app.js) (le icone in [icons.js](icons.js), i colori in [style.css](style.css)):

- `I18N`: testi dell'interfaccia principale per ogni lingua; per aggiungerne una basta un nuovo blocco con le stesse chiavi.
- `DEFAULTS`: ricerche, collegamenti, marcatori e posizione iniziali.
- `ENGINES`: elenco dei motori di ricerca proposti.
- `holidays()`: elenco delle festività.
- `MARKER_COLORS`: colori disponibili per i marcatori.
- `BRACE_MIN_PX`: larghezza minima di un periodo per essere disegnato con la parentesi invece che con lo spillo verso il basso.
- `BRAND_ICONS`, `GENERIC_ICONS` e `BRAND_HOSTS`: icone disponibili per i collegamenti e domini riconosciuti in automatico.
- Variabili CSS in `:root`: palette dei temi chiaro e scuro.

## Layout

- Desktop: data, grafico del sole e orologio in alto; calendari a sinistra e ricerche/collegamenti a destra; linea dell'anno in fondo.
- Sotto 1250 px l'orologio scompare e le colonne si impilano; sotto 900 px sparisce anche il grafico del sole e i calendari vanno uno sotto l'altro.
- Sopra 2000 px (es. monitor 27" QHD) tutta la pagina viene ingrandita in proporzione.
