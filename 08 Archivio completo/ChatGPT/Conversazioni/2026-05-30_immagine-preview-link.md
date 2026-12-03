# Immagine preview link

- Data: 30/05/2026 14:34
- ID: 6a1ad909-19cc-83eb-ae4d-3ba00c7842a2
- Messaggi: 4
- Modello predefinito: auto
- Fonti web: 12

## **Edoardo** 14:34

Allora, sai che quando apri un link da WhatsApp o Facebook... No, scusami, da WhatsApp, TikTok... No, scusami, da WhatsApp, Telegram... Prendi solo WhatsApp e Telegram. Quando tu mandi un link, oltre al link, quando lo stai inviando, oltre al link normale c'è anche l'immagine preview del sito. Ecco, io ho fatto un sito con Netlify, vabbè, l'ho fatto per conto mio. Poi il server, appunto, lo sta gestendo Netlify e vorrei che quando mandi il link al utente ci sia un'immagine più o meno insieme al link che io mando. Ecco, come si fa questa cosa?

## **GPT** 14:34 (gpt-5-5)

😄 Certo, ho capito cosa intendi.

Quella "card" con immagine, titolo e descrizione che compare su WhatsApp e Telegram quando incolli un link si basa sui **meta tag Open Graph (OG)** presenti nella pagina web.

Per farla apparire devi aggiungere nel `<head>` del tuo sito qualcosa del genere:

```html
<!-- Open Graph -->
<meta property="og:title" content="Titolo del tuo sito">
<meta property="og:description" content="Breve descrizione del sito">
<meta property="og:image" content="https://tuosito.netlify.app/preview.jpg">
<meta property="og:url" content="https://tuosito.netlify.app">
<meta property="og:type" content="website">

<!-- Twitter/X (utile anche per alcune app) -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="Titolo del tuo sito">
<meta name="twitter:description" content="Breve descrizione del sito">
<meta name="twitter:image" content="https://tuosito.netlify.app/preview.jpg">
```

### Requisiti dell'immagine
✅ Deve essere pubblicamente accessibile tramite URL.

✅ Formato JPG o PNG.

✅ Consigliata dimensione:

```text
1200 × 630 px
```

✅ Peso possibilmente sotto 1 MB.

---

### Se usi Netlify

1. Carica l'immagine nel progetto (es. `preview.jpg`).
2. Inserisci i meta tag nel file HTML principale.
3. Pubblica nuovamente su Netlify.
4. Aspetta qualche minuto perché WhatsApp e Telegram aggiornino la cache.

---

### Per verificare se funziona

Puoi usare:

- urlOpen Graph Debugger di Facebookhttps://developers.facebook.com/tools/debug/
- urlTelegram Web Preview Testerhttps://telegram.me/iv?url=https://example.com&rhash=[NUM]

---

Se mi mandi:
- il link del sito Netlify
- oppure il tuo `index.html`

posso dirti esattamente dove inserire i meta tag e anche controllare perché la preview potrebbe non comparire.

## **Edoardo** 14:44

https://deft-crepe-61213b.netlify.app/

## **GPT** 14:44 (gpt-5-5)

😄 Ho provato a controllare il link che hai mandato, ma il crawler che ho a disposizione non riesce a leggere il contenuto della tua pagina e vede solo informazioni generiche di Netlify. citeturn0search0turn0search3

Per capire esattamente perché WhatsApp e Telegram non mostrano l'anteprima, mi serve uno di questi:

1. Il file `index.html`
2. Uno screenshot della sezione `<head>` del tuo HTML
3. Oppure il codice sorgente completo della pagina

Nel frattempo puoi fare una verifica velocissima:

Apri nel browser:

```text
view-source:https://deft-crepe-61213b.netlify.app/
```

e cerca:

```html
<meta property="og:title">
<meta property="og:description">
<meta property="og:image">
<meta property="og:url">
```

Se non esistono, WhatsApp quasi certamente non può generare la preview.

L'esempio minimo funzionante è:

```html
<head>
  <title>WhyEd</title>

  <meta property="og:title" content="WhyEd">
  <meta property="og:description" content="La descrizione che apparirà nella preview">
  <meta property="og:image" content="https://deft-crepe-61213b.netlify.app/preview.jpg">
  <meta property="og:url" content="https://deft-crepe-61213b.netlify.app/">
  <meta property="og:type" content="website">

  <meta name="twitter:card" content="summary_large_image">
</head>
```

L'immagine `preview.jpg` deve essere raggiungibile direttamente. Se aprendo:

```text
https://deft-crepe-61213b.netlify.app/preview.jpg
```

vedi l'immagine nel browser, allora è configurata correttamente.

Se mi incolli qui il tuo `index.html`, posso indicarti la riga precisa da aggiungere e, se vuoi, prepararti il codice già pronto da sostituire senza dover cercare nulla.

> fonti web (12): [Netlify: Documentation](https://netlify-home-site.netlify.app/docs?utm_source=chatgpt.com) · [Start pathways | Netlify Docs](https://docs.netlify.com/get-started/?utm_source=chatgpt.com) · [Start pathways | Netlify Docs](https://docs.netlify.com/start/overview/?utm_source=chatgpt.com) · [Deploys | fl-camp-app | Netlify](https://app.netlify.com/sites/fl-camp-app/deploys?utm_source=chatgpt.com) · [[Support Guide] Tips & Tricks for browsing different deploys](https://answers.netlify.com/t/support-guide-tips-tricks-for-browsing-different-deploys-of-the-same-site/36552?utm_source=chatgpt.com) · [Manage deploys | Netlify Docs](https://docs.netlify.com/deploy/manage-deploys/manage-deploys-overview/?utm_source=chatgpt.com) · [glittery-crepe-e0c218.netlify.app Reviews | scam or legit ch](https://www.scamadviser.com/check-website/glittery-crepe-e0c218.netlify.app?utm_source=chatgpt.com) · [deft-bunny-7c49c9.netlify.app Reviews | scam or legit check](https://www.scamadviser.com/check-website/deft-bunny-7c49c9.netlify.app?utm_source=chatgpt.com) · ...
