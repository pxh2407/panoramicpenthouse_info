# Attico Panoramico — Guida ospiti (app per il telefono)

App web statica per gli ospiti dell'Attico Panoramico di Milazzo, consultata **solo da cellulare** durante il soggiorno.
**Online:** https://pxh2407.github.io/panoramicpenthouse_info/ — questo indirizzo è stampato sui **QR code nella casa: NON cambiarlo mai**.

## Storia
- Dal **2026-10-06** a questo indirizzo c'è la **nuova app** (rifatta il 2026-10-05, prima provata a parte in `CLAUDE\ATTICO OSPITI NUOVA APP`, cartella ora superata).
- La **vecchia app** è salvata: cartella `CLAUDE\ATTICO PER INTERNO - BACKUP vecchia app 2026-10-06` + segnalibro git `vecchia-app-2026-10-06` (per ripristinarla: `git checkout vecchia-app-2026-10-06 -- index.html app.js style.css termostato.html`).

## File
- `testi.js` — **TUTTI i contenuti**, in 6 lingue (it/en/de/fr/es/hu; **ungherese aggiunto il 2026-12-29**, forma di cortesia plurale "Önök"): etichette (UI), calendario rifiuti, guida della casa, chiavi, dintorni, cose da fare, numeri. Per correggere un testo si tocca solo qui, in tutte e 6 le lingue.
- `app.js` — solo il funzionamento (disegna le pagine da testi.js).
- `index.html`, `style.css`, `manifest.json`, `termostato.html` (simulatore, it/en con `?lang=en`, pulsante dorato "←"), `images/`.
- Cache busting `?v=N` in index.html: incrementarlo a ogni modifica.
- `fete-saint-etienne.html` — pagina a sé (in francese) sulla Festa di Saint-Étienne 2026, non collegata all'app; si condivide direttamente: https://pxh2407.github.io/panoramicpenthouse_info/fete-saint-etienne.html
- `Locandina Raccolta Differenziata IT/EN.pdf` — si rigenerano con `python crea_locandine_rifiuti.py` (lista `GIORNI` in cima allo script).
- In `images/` ci sono anche foto della vecchia app non più usate: lasciate apposta (non danno fastidio).

## Funzioni
- 4 schede in basso: Home · La casa · Dintorni · Aiuto; i dettagli si aprono in una "scheda" che sale dal basso.
- Home: meteo dal vivo (Open-Meteo, senza chiave), riquadro "Oggi" (rifiuti di stasera + fascia di silenzio calcolati dall'ora), pulsanti rapidi, regole della casa, contatti.
- Lingua automatica dal telefono, ricordata; ricerca nella guida; lettura ad alta voce; copia password WiFi.
- Barra in basso (2026-10-06, su richiesta "belli e grandi"): 4 riquadri arrotondati con sfumatura (Home blu, La casa oro, Dintorni verde mare, Aiuto rosso) e disegno bianco (casetta, divano, segnaposto, salvagente); classi `.tab-ico--*`; barra alta 92px (`--tab-h`); pulsante attivo con cornice dorata. Prima provati e scartati: emoji 🛋️, libretto 📖, divano a linee, divano colorato.
- Aiuto: accanto a ogni numero utile c'è la cornetta 📞 (`.numero__tel`, 2026-10-06).
- Pulsante rapido "Mangiare" (`#btnMangiare`): scheda con SOLO ristoranti e bar (prima categoria di DINTORNI).

## Dati aggiornati
- Pulizia professionale **€ 70 a intervento** (2026-07-18).
- Imposta di soggiorno (2026-12-30, dati forniti dall'utente): **€ 1,00** dal 15 giugno al 15 settembre, **€ 0,80** dal 16 settembre al 14 giugno, per ospite e per notte, massimo 5 notti; esenti sotto i 13 anni. Prima la guida diceva sempre 1 €. ⚠️ Se cambia, aggiornare anche il registro prenotazioni sul PC (Impostazioni).
- Calendario rifiuti (2026-09-26): Dom umido · Lun indifferenziato · Mar carta · Mer umido · Gio plastica · Ven umido e vetro · Sab nessuna raccolta. Sta in `RIFIUTI_CALENDARIO` in testi.js (indice 0 = domenica). ⚠️ Se cambia, aggiornare SIA testi.js SIA le locandine PDF.

## Contatti con l'host: SOLO messaggi
- Nessun pulsante "Chiama" verso l'host (ospiti quasi tutti stranieri, l'utente preferisce scrivere): solo WhatsApp. Restano chiamabili i numeri dei ristoranti, della Guardia medica e delle emergenze.

## Mappe
- Leaflet 1.9.4 da cdnjs + tessere **OpenStreetMap standard**. ⚠️ CARTO ora chiede una API key: non usarlo.
- Aprendo index.html con doppio clic dal PC le mappe NON si vedono (OSM vuole un sito di provenienza): normale, online funzionano.
- In `app.js` la variabile `L` è la LINGUA: Leaflet si usa come `LF = window.L`.
- Ogni luogo ha `pos: [lat, lng]`; distanza/tempo a piedi stimati (linea d'aria × 1,3, ~4,5 km/h). Scheda di ogni luogo: mappa piccola casa→luogo + pulsante Google Maps.
- Dintorni comincia SUBITO con l'elenco dei luoghi. La mappa generale con i filtri per categoria è stata TOLTA il 2026-10-22 su richiesta (sul telefono riempiva lo schermo e non si capiva che sotto c'era altro): non rimetterla. Copia prima del cambio: cartella `ATTICO PER INTERNO - BACKUP prima di togliere la mappa 2026-10-22` + tag `prima-di-togliere-la-mappa-2026-10-22`.
- Foto dei luoghi solo se vere (Conad, colonnina EV, Castello, Piscina di Venere): le vecchie schermate di percorsi Google non si usano.

## Isole Eolie (2026-10-06)
- Nella scheda "Imbarco per le Isole Eolie" (luogo con `eolie: true`) c'è la cartina illustrata e animata copiata dal sito www.atticopanoramico.it (`cartinaEolie()` in app.js, dati `ISOLE` ed `EOLIE` in testi.js, stili `.eolie`/`.eo-*`); scritte ingrandite per il telefono, didascalia tolta.
- Imbarco VERIFICATO su internet: aliscafi Liberty Lines terminal Via Amm. Luigi Rizzo (38.2184, 15.2408) ≈ 13 min/950 m; traghetti Siremar biglietteria Via dei Mille 26. Il vecchio segnaposto (Via Tindaro La Rosa 90) era sbagliato.

## Solo telefono
- Foto sempre a tutta larghezza, una sotto l'altra, mai tagliate (`.foto-in`, `object-fit: contain`); niente gallerie a scorrimento laterale.
- Dove una scheda ha più foto, ognuna sta DENTRO il testo (in `corpo`, 6 lingue) sopra la frase che descrive: rifiuti, luce veranda, videoproiettore.
- Luce veranda: `Luce-Veranda1.jpg` = cucina ("VERANDA LIGHT SWITCH"), `Luci-Veranda2.jpg` = bagno (accanto a "ACQUA CALDA").
- Chiavi: `images/Chiavi.jpg` con numeri 1-6 in tondi blu grandi; nell'elenco numeri in tondi blu.

## Copertina del link (2026-10-06)
- Su richiesta dell'utente il link ha di nuovo un'anteprima con immagine: `images/copertina.jpg` 1200×630 (Castello + logo + "Panoramic Penthouse" + "Regole della casa e informazioni utili per gli ospiti" IT/EN). Si rifà con `python crea_copertina.py`. Meta `og:*` in testa a index.html.
- WhatsApp conserva a lungo le vecchie anteprime: per vedere quella nuova può servire incollare il link in una chat nuova.

## Icone (2026-10-06)
- Niente emoji: i disegni sono in `icone.js` (`ico(nome)` = disegno a linee, `tessera(nome, colore)` = disegno bianco in riquadro colorato). In testi.js `icona:` contiene il NOME del disegno; ogni categoria della guida ha un `colore`. In index.html i segnaposto `<span data-ico="nome">` vengono riempiti all'avvio. Uniche emoji rimaste: bandierine delle lingue.
- Copia prima del cambio: cartella `ATTICO PER INTERNO - BACKUP prima delle icone 2026-10-06` + tag `prima-delle-icone-2026-10-06`.

## Link esterni nella lingua dell'ospite (2026-10-22)
- REGOLA: ogni link esterno a un sito multilingue apre la versione nella lingua dell'ospite, e i tour si aprono DIRETTAMENTE (senza pagine intermedie). In testi.js `url` può essere una stringa oppure `{ it, en, de, fr, es, hu }`; la funzione `urlLingua()` in app.js sceglie la lingua, e se manca usa `en`. Mettere una lingua SOLO dopo aver verificato che la pagina sia davvero tradotta.
- Ungherese (2026-12-29): solo Airbnb (`airbnb.hu`, verificato). `tripadvisor.co.hu` rimanda al sito inglese; per gli altri siti la versione hu non è stata verificata: si apre l'inglese. Simulatore del termostato: in inglese anche per hu (il pulsante lo dice).
- Verificati: Airbnb (.it/.com/.de/.fr/.es), Tripadvisor (stessi domini), Navisal (EN/DE/FR/ES), Clarissa (en/fr/es), Viamar (en/fr), Sicilia Antica (en/fr: le pagine de/es hanno testi in francese), MilazzoForYou (en), sicilia.info (en/fr/es). Solo italiano: Tarnav, Inshare, farmacie di turno. Solo inglese: dotsonmaps.
- Indicazioni Google Maps: `&hl=` + lingua.

## Tour virtuali (2026-10-22)
- In un luogo di DINTORNI, `tour: { url, testo, icona }` aggiunge nella scheda un pulsante verso il tour (nuova scheda del browser); `testo` = chiave UI in 6 lingue.
- Castello: il visore Tourmake si apre direttamente: `tourmake.net/it/tour/a0d252477faa651f99075e4b607538c6` in italiano, `/en/` nelle altre lingue (de/fr/es esistono ma mostrano i testi in italiano). Prima era la pagina `innovame.it/castellomilazzo/`, che lo contiene. MuMa – Museo del Mare (in "Da vedere", nel Castello, pos da OpenStreetMap, senza foto: non ne abbiamo una vera): tour 3D Matterport (verificati). Il pulsante apre DIRETTAMENTE il visore, senza passare dalla pagina del museo (che ha un banner cookie e un secondo link): in italiano `my.matterport.com/show/?m=uHNcCxWxhFx&play=1` ("MuMa Museo del Mare Milazzo - ITA"), in en/de/fr/es `my.matterport.com/show/?m=vLiSfTfMBqh&play=1` ("MuMa Milazzo Sea Museum - ENG"). Per questo `tour.url` può essere `{ it, en }`. Pagine del museo: `mumamilazzo.com/tour-3d-del-museo/` e `/en/3d-tour-of-museum/`.
- Eolie: `eoliesicilia.it` SCARTATO (certificato HTTPS non valido, il telefono mostra un avviso); nessuna alternativa affidabile trovata, quindi nessun pulsante.
- Copia prima del cambio: cartella `ATTICO PER INTERNO - BACKUP prima dei tour virtuali 2026-10-22` + tag `prima-dei-tour-virtuali-2026-10-22`.

## Testata (2026-10-14)
- La foto in alto nella Home è `images/Castello-aereo-3.webp` (1600×1074, veduta aerea del Castello con la spiaggia di Ponente e il Capo, fornita dall'utente il 2026-10-14, seconda della giornata). Posizione `45% 55%` in `.hero__img` (castello al centro sul telefono).
- Precedenti, rimaste in images/: `Castello-aereo-2.webp` (prima foto del 2026-10-14), `Castello-aereo.webp` (testata dal 2026-10-13 al 14, da great-sicily.com) e `Castello.webp` (la usa ancora la copertina del link).

## Tolto su richiesta (non rimettere)
- Recensioni, lettera di benvenuto, sezione "Tornate a trovarci / Disponibilità" (2026-10-05).
- Numeri utili: gruppo "Uffici pubblici" (Comune, URP, INPS, ecc.) tolto il 2026-10-06. Restano Emergenze, Salute, Sicurezza e strada.

## Anteprima e pubblicazione
- Anteprima locale: configurazione `attico-per-interno` in `CLAUDE\.claude\launch.json`.
- Repo https://github.com/pxh2407/panoramicpenthouse_info — branch locale `master` → remoto `main`: `git push origin master:main`.
- Dopo ogni modifica: aggiornare questo file, incrementare `?v=N` e fare push senza attendere richiesta.
- GitHub Pages a volte resta in coda o fallisce (guasti di GitHub Actions): controllare con l'API `actions/runs` e, se fallito, `POST pages/builds` (token da `git credential fill`; `gh` non è installato).
