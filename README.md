# Sito personale - Giovanni Migliorisi

Sito personale di un event manager: home, curriculum e contatti. Progetto del corso HTML e CSS del Master "AI e Agenti AI per il Business" (UniMarconi e start2impact).

**Sito online:** https://giovannimigliorisi1996-sudo.github.io/sito-personale/

## Contenuto

| File o cartella | Cosa contiene |
| --- | --- |
| `index.html` | Home: presentazione, numeri, progetti, metodo di lavoro |
| `cv.html` | Curriculum in HTML, con regole per la stampa |
| `contatti.html`, `grazie.html` | Modulo dimostrativo (non invia dati) e pagina di conferma |
| `scss/` | Sorgenti Sass: variabili, mixin, base, componenti, pagine |
| `css/style.css` | Foglio di stile compilato da Sass |
| `vendor/` | Bootstrap 5.3.9, senza CDN esterni |
| `img/` | Foto, favicon, illustrazioni SVG, immagine per la condivisione |

## Tecnologie

HTML5 semantico, Sass, Flexbox, CSS Grid, Bootstrap 5, tag Open Graph. Layout responsive da 360 px in su e contrasto dei testi di almeno 4,5:1.

## Compilare il CSS

```
npx sass --no-source-map scss/style.scss css/style.css
```
