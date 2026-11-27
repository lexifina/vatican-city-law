# Struttura / Structure

| Cartella | Contenuto |
| --- | --- |
| `legge-fondamentale/` | La Legge fondamentale dello Stato della Città del Vaticano (2000, 2023, 2026), un file per articolo (`art-008.md`) |
| `leggi/<anno>/<numero>-<oggetto>/` | Una legge, per anno e numero romano (in minuscolo), es. `leggi/2020/cccli-legge-ordinamento-giudiziario-stato-citta-vaticano/`; le leggi del 1929 (`leggi/1929/iv-.../`) dal Supplemento AAS N. 1 |
| `decreti/<anno>/<numero>-<oggetto>/` | Un decreto (del Presidente del Governatorato, della Pontificia Commissione) |
| `ordinanze/<anno>/<numero>-<oggetto>/` | Un'ordinanza, tra cui gli aggiornamenti della lista dei soggetti che minacciano la pace e la sicurezza internazionale |
| `trattati/<anno>/<mmgg>-<oggetto>/` | Un trattato o una convenzione di cui la Santa Sede è parte, nell'elenco del Governatorato |
| `altri-atti/<anno>/<mmgg>-<oggetto>/` | Altri atti normativi (statuti, chirografi istitutivi) |

Ogni cartella ha un file per articolo (`art-012.md`, `art-012-bis.md`), il preambolo (`preambolo.md`), la formula
finale (`formula-finale.md`), gli allegati (`allegati.md`) e un `README.md` con la fonte e le disposizioni. Gli atti
senza articoli (molte ordinanze) hanno il testo in `testo.md`. Nessuna cartella supera 1.000 voci. I numeri romani
ricominciano a ogni pontificato (LXXI, art. 2, n. 1), quindi la cartella porta l'anno.

Each act folder holds one file per article; acts without articles keep their operative text in `testo.md`.

## Date / Dates

Ogni atto è un commit datato alle 12:00 (Europe/Vatican) del giorno di entrata in vigore, ripetuto nel trailer
`In-force:`; `In-force-basis:` dice da dove viene quel giorno:

- `own-date`: il giorno che l'atto stesso fissa ("entra in vigore il 1° gennaio 2025");
- `promulgation-day`: l'atto entra in vigore "immediatamente" o con la promulgazione: il giorno della formula
  finale ("Città del Vaticano, ...");
- `publication`: solo per le leggi del 1929, pubblicate nel Supplemento AAS N. 1 del 7 giugno 1929;
- `exchange-of-ratifications`: il Trattato lateranense (7 giugno 1929).

Gli atti in vigore il settimo giorno dalla pubblicazione (LXXI, art. 2, n. 2) o "con la pubblicazione" sono
trattenuti: il giorno di pubblicazione nel Supplemento degli Acta Apostolicae Sedis non è nell'archivio. Gli atti
anteriori al 1970 sono datati 1970-01-01, con il giorno reale nell'oggetto e nel trailer `In-force:`. Nessuna data
è il giorno in cui abbiamo scaricato qualcosa.
