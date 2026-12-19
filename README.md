# Lista della spesa

Lista della spesa in una sola pagina, pensata per l'iPhone. Si aggiungono i prodotti per reparto, si spuntano mentre si fa la spesa e si svuotano i presi con un tocco.

## Uso

- Aggiungi un prodotto, scegli il reparto e tocca "Aggiungi".
- Tocca un prodotto per segnarlo come preso, la × per eliminarlo.
- "Svuota i presi" toglie tutti i prodotti spuntati.

La lista si salva nel browser del dispositivo (localStorage): resta su quel dispositivo e in quel browser, non si sincronizza tra telefono e computer.

## Pubblicazione con GitHub Pages

1. Nel repository vai su Settings, Pages.
2. In "Build and deployment" scegli "Deploy from a branch", ramo `main`, cartella `/ (root)`.
3. Apri l'indirizzo che GitHub mostra e, in Safari, usa Condividi, "Aggiungi a Home" per averla come app.

## Modifica

Tutto è in `index.html` (stile e codice inclusi). I reparti si cambiano nell'elenco `cats` dentro il blocco `<script type="application/json" id="state">`.
