# Studio Laddaga — sito web

Sito statico (HTML, CSS e JavaScript vanilla) di Antonella Laddaga, fisioterapista a Gravina in Puglia.
Pubblicato automaticamente da Vercel a ogni push su `main`.

## Struttura

```
index.html            home
css/style.css         unico foglio di stile (home, blog e articoli)
js/main.js            menu mobile, filtro del blog, invio form Formspree, anno nel footer
img/                  logo, favicon, foto (antonella-cutout: PNG + versione WebP leggera)
blog/index.html       indice del blog con filtro per area (Colonna, Arto superiore, Arto inferiore, Altro)
blog/*.html           31 articoli, tutti con la stessa struttura (page-hero + article + article-cta)
sitemap.xml, robots.txt
```

## Brand

Colori del logo definiti come variabili in `css/style.css`: viola `#5B3A8E`, lilla `#C3B3DF`,
testo `#22302D`, crema `#F2F0EB`. Il verde è usato solo per WhatsApp.

## Dati da completare

Mancano ancora, e non compaiono più nelle pagine: il profilo Instagram e la partita IVA
(da aggiungere nel piè di pagina e in `privacy.html` quando disponibili).

Le foto illustrative sono in `img/blog/`, con gli autori elencati in `img/blog/CREDITI.md`.

Per attivare il modulo di prenotazione, in `index.html` sostituire `IL_TUO_ID`
nell'attributo `action` del form con l'ID del proprio form Formspree.

## Anteprima locale

Aprire `index.html` nel browser, oppure servire la cartella con un qualsiasi server statico.
