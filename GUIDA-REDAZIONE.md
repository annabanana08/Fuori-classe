# Guida per la redazione di Penna & Pixel

Come pubblicare un articolo sul sito Fuori Classe, senza toccare il codice.

## 1. Preparate la foto (facoltativo)

- Formato JPG, larghezza massima 1600 pixel, peso sotto 1 MB.
- Nome semplice, senza spazi né accenti: `festa-natale.jpg`.
- Nel repository aprite la cartella **img**, poi **Add file › Upload files**, trascinate la foto e cliccate **Commit changes**.

## 2. Create l'articolo

1. Aprite la cartella **_posts**.
2. Cliccate **Add file › Create new file**.
3. Come nome scrivete la data e il titolo, tutto minuscolo e con i trattini:
   `2026-12-20-festa-di-natale.md`
   (anno-mese-giorno-titolo, sempre con **.md** alla fine).
4. Copiate e incollate questo modello, poi completatelo:

```
---
title: "Il titolo dell'articolo"
autore: Nome C.
categoria: Scuola
sommario: "Una o due righe che riassumono l'articolo."
immagine: /img/festa-natale.jpg
didascalia: "Breve descrizione della foto"
---

Qui inizia il testo dell'articolo. Si scrive normalmente.

Per andare a capo e iniziare un nuovo paragrafo, lasciate una riga vuota.

## Un sottotitolo

Altro testo. **Grassetto** tra due asterischi doppi, *corsivo* tra due asterischi singoli.

> Una citazione si scrive così, con il segno > all'inizio.
```

5. Cliccate **Commit changes**. Dopo 2-3 minuti l'articolo è online, in home e nella pagina Penna & Pixel.

## Regole d'oro

- Le righe tra i due `---` vanno lasciate così: cambiate solo il testo dopo i due punti.
- Se il titolo o il sommario contengono i due punti (:), teneteli tra virgolette.
- Niente foto? Cancellate le righe `immagine` e `didascalia`.
- **Categorie**: usate sempre le stesse parole (per esempio Scuola, Territorio, Cultura, Sport, Interviste), così i filtri funzionano.
- **Privacy**: firmate con nome e iniziale del cognome. Pubblicate foto di studenti solo se la scuola ha la liberatoria.

## Correggere o togliere un articolo

- Per correggere: aprite il file in **_posts**, cliccate la matita, modificate e **Commit changes**.
- Per toglierlo: aprite il file, menu **…** in alto a destra › **Delete file**.
- Ogni versione precedente resta in **History**: un errore si può sempre annullare.
