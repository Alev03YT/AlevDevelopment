# AlevDevelopment

**Versione 1.2 — Studio digitale indipendente**

## Contenuto
- `index.html`: sito responsive, 11 servizi, tre pacchetti, assistenza mensile, portfolio, FAQ, configuratore dei preventivi e archivio bozze.
- `admin.html`: Control Center locale con progetti, riferimenti clienti, assistenza, scadenze, incassi, canoni e backup.
- `demo.html`: cinque esempi interattivi per ristoranti, officine, saloni, negozi e magazzino; dati fittizi, nessun invio o acquisto.
- `sales.html`: generatore locale di messaggi commerciali personalizzati e link per settore, accessibile dal Control Center. Nessuna autenticazione o invio.
- `opportunita.html`: registro locale delle opportunità, filtri, stati, valori, prossime azioni, note, backup e proposte stampabili.
- `config.js`: recapiti pubblici ufficiali e URL del sito. Compilare soltanto con dati autorizzati; nessun segreto.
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
- Portfolio: AgroTritura è un progetto reale; gli altri sono concept dimostrativi navigabili.
- Prezzi iniziali indicativi, da verificare rispetto a ore, costi e regime fiscale.
- Prima della produzione: configurare dominio/hosting, recapiti ufficiali, privacy e condizioni, backend protetto, invio preventivi, database e test end-to-end.
- Nessuna licenza open source è stata aggiunta.

## Novità v1.2
Configuratore con stampa / Salva come PDF. Email e WhatsApp opzionali, attivati solo dopo la configurazione dei recapiti; aprono il client dell'utente senza invio automatico. Registro opportunità e proposte commerciali stampabili, collegati al Control Center. Tutti gli strumenti interni sono prototipi locali pubblicamente raggiungibili, non aree protette.

## Configurazione prima del lancio
1. Scegliere hosting adatto all'uso commerciale e pubblicare i file.
2. Verificare URL pubblico e modificare `config.js` con email e/o WhatsApp ufficiale autorizzati.
3. Verificare informazioni fiscali e legali, privacy e condizioni con un professionista; non presentare una proposta come contratto automatico.
4. Testare da telefono e PC link, stampa PDF e apertura dei recapiti. Per dati clienti, tracking condiviso, ticket online, pagamenti e accessi serve un backend protetto.
5. Proporre i servizi tramite canali appropriati e con i consensi richiesti. Un recapito pubblico non equivale a consenso al marketing elettronico.

## Novità v1.1
Vetrina chiara con struttura orientata al cliente, confronto prezzi, CTA mobile e link diretti ai concept. Il contatto consente di copiare un testo e rispondere al canale già aperto; con recapiti configurati apre anche il client email/WhatsApp. Non è un modulo di invio. Prima di promuovere il sito occorre verificare la pubblicazione, configurare un recapito commerciale e testare le pagine nei browser.

## Verifiche manuali suggerite
1. Provare menu e sezioni su smartphone e PC.
2. Scegliere Business (199 €) e SEO avanzata (79 €): totale atteso 278 €. Basic: 19,90 €/mese separati.
3. Salvare, aprire e scaricare una bozza; esportare e importare il JSON.
4. Nel Control Center creare e modificare un progetto di prova, registrare un riferimento cliente e un ticket.
5. Esportare e importare il backup, verificando conteggi e importi.

6. Aprire demo.html?settore=ristorazione e provare riepilogo tavolo; ripetere per officina, benessere, negozio e gestionale.
7. Aprire sales.html, inserire l'URL pubblicato e verificare che il link generato apra la demo corretta. Nessun invio automatico.
