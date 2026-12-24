# Pagina ripetizioni (SitoRiccardoBuzzolan)


## Scopo
Pagina sulle ripetizioni a Schio, Vicenza e online. Il contatto si prepara via WhatsApp o email, senza backend.

## Stack
HTML, CSS e JavaScript nativi. Nessun framework, package manager o variabile ambiente. Node 22 o successivo solo per i controlli.

## Comandi
- `node --test tests/*.test.mjs`
- `node scripts/check-site.mjs`

## Repo e deploy
- GitHub: riccardobuzzolan/SitoRiccardoBuzzolan, branch main
- Produzione e canonical: https://riccardobuzzolan.github.io/SitoRiccardoBuzzolan/ (GitHub Pages)
- Copia Vercel: https://riccardo-portfolio-ripetizioni.vercel.app/. ID del progetto Vercel: da verificare
- Firebase: non usato

## Vincoli
- Canonical, Open Graph, sitemap e robots puntano alla copia GitHub Pages.
- Titolo, descrizione, Open Graph e h1 parlano di ripetizioni e restano diversi da quelli del portfolio: due pagine quasi uguali si fanno concorrenza in indice.
- Gli header di sicurezza esistono solo sulla copia Vercel (`vercel.json`): non dichiararli per GitHub Pages.
- I contenuti esterni si caricano solo con il consenso del visitatore.

## docs e _privato
- Nessun file aggiunto in `docs\` (il repo è pubblico). Il materiale non pubblicato sta in `_privato\`, ignorato da git.

## Stato (17/12/2026)
Clone pulito di main 919ea74 ("Privacy e sicurezza frontend: rilascio verificato").

## Prossimo intervento
Da verificare.
