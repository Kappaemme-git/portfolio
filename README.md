# Kappaemme — Portfolio

Sito personale di **Francesco Mistero** (Kappaemme), studente di Computer Science. Portfolio in stile nero minimal (ispirato a X e SpaceX): fondo `#000`, linee sottili, tipografia Geist e Geist Mono, etichette `~/section` e caret blu.

## [Tiko](https://www.kappaemme.dev/tiko/)

Il progetto riunisce le cinque schermate per iPhone e il sito [hitiko.online](https://hitiko.online/).

[![Homepage di Tiko con la spesa mensile e i prossimi rinnovi](images/tiko/site.jpg)](https://hitiko.online/)

## Pagine e file

- `index.html` — pagina principale del sito. Contiene le sezioni Work (con anteprima al passaggio del mouse), On X (card trascinabili), Codex skills, Grok bots, Stack, Log e Contact. Lo stile è inline.
- `tiko/index.html` — galleria di cinque schermate dell’app con dati di esempio e collegamento al sito. Le immagini sono in `images/tiko/`.
- `coffee/index.html` — pagina di supporto con donazione tramite Stripe, nello stesso stile.
- `images/` — contiene:
  - foto e icone dei prodotti;
  - `stack/` con i loghi dello stack;
  - `bots/` con gli avatar animati dei bot;
  - `og/` con le immagini di anteprima dei link (1200×630).
- `favicon.svg` — favicon nera KM.
- `vercel.json` — redirect delle vecchie pagine: `/skills` porta a `/#skills` e `/grok-bot` porta a `/#bots`.
- `design/black-hybrid/` — prototipo di riferimento, con `og/*.html` per rigenerare le anteprime.

Il sito è statico, senza framework o build. I percorsi locali sono relativi.

Le pagine includono i tag Open Graph e Twitter e lo snippet Vercel Web Analytics. Il link Stripe è `https://buy.stripe.com/bJedR96H14WF5xmezS57W03`.

## Anteprima locale

Dalla radice del repository:

```sh
python3 -m http.server 8769
```

Apri `/` oppure `/coffee/`.
