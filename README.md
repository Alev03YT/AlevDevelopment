# AlevDevelopment

**Versione 1.0 — Studio digitale indipendente**

## Contenuto
- `index.html`: sito responsive, 11 servizi, tre pacchetti, assistenza mensile, portfolio, FAQ, configuratore dei preventivi e archivio bozze.
- `admin.html`: Control Center locale con progetti, riferimenti clienti, assistenza, scadenze, incassi, canoni e backup.
- HTML, CSS e JavaScript senza dipendenze esterne.

## Anteprima
Aprire index.html e admin.html nel browser oppure eseguire dalla cartella del repository:
```sh
python3 -m http.server 8000
```
Aprire http://localhost:8000/ e http://localhost:8000/admin.html.

## Pubblicazione
Usare un hosting statico che consenta l'uso commerciale previsto. Per una demo non commerciale, se compatibile con le condizioni di GitHub Pages: Settings > Pages > Deploy from a branch > main > / (root). Il sito non viene pubblicato automaticamente da questo commit.

## Limiti della versione
- Preventivi indicativi calcolati nel browser, esportabili in testo; nessun invio al titolare.
- Bozze e Control Center persistono in localStorage sullo stesso browser, con backup JSON e importazione.
- Nessuna autenticazione, API, database remoto, fatturazione, pagamento o tracking condiviso. Il pannello è una pagina dimostrativa pubblica: usare solo dati di prova, non dati riservati.
- Portfolio: AgroTritura è un progetto reale; gli altri sono concept dimostrativi.
- Prezzi iniziali indicativi, da verificare rispetto a ore, costi e regime fiscale.
- Prima della produzione: configurare dominio/hosting, recapiti ufficiali, privacy e condizioni, backend protetto, invio preventivi, database e test end-to-end.
- Nessuna licenza open source è stata aggiunta.

## Verifiche manuali suggerite
1. Provare menu e sezioni su smartphone e PC.
2. Scegliere Business (199 €) e SEO avanzata (79 €): totale atteso 278 €. Basic: 19,90 €/mese separati.
3. Salvare, aprire e scaricare una bozza; esportare e importare il JSON.
4. Nel Control Center creare e modificare un progetto di prova, registrare un riferimento cliente e un ticket.
5. Esportare e importare il backup, verificando conteggi e importi.
