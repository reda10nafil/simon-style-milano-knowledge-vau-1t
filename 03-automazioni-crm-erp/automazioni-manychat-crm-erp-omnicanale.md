# Automazioni ManyChat, CRM, ERP e omnicanale — regole e consigli

Preparato il 15 dicembre 2026 per Simon Style Milano e il futuro nuovo brand.
Contesto: pellicce reali e capi rigenerati circa €700–€4.000, circa 40–50 vendite mensili già via WhatsApp, inventario negozio/magazzino collegato a un sistema omnicanale con Instagram, TikTok e WhatsApp.

## Principio generale

L'automazione deve fare tre lavori:

1. Rispondere subito quando la persona ha mostrato interesse.
2. Qualificare senza sembrare un robot: capo, taglia, città/paese, lingua, urgenza.
3. Passare a una persona vera nel momento giusto, con tutti i dati già nel CRM.

Non deve mai: scrivere a chi non ha interagito, insistere dopo un rifiuto, promettere disponibilità non verificata, bloccare un pezzo unico senza regola chiara.

## Architettura consigliata

```text
Instagram Reel / TikTok / Sito / Negozio / Evento
        |
ManyChat (commento INFO, DM, risposta Storia, WhatsApp)
        |
Webhook / External Request / API
        |
CRM (contatto, lead, pipeline, consensi, conversazioni)
        |
ERP / inventario (SKU, pezzo unico, taglia, magazzino, prezzo, stato)
        |
E-commerce / POS negozio / WhatsApp Business Platform
```

Regola: **una sola fonte di verità per l'inventario**. Se un pezzo è unico, ERP deve dire in tempo reale: disponibile, riservato, venduto, in negozio, in evento, in transito. ManyChat, sito, TikTok Shop e WhatsApp devono leggere lo stesso stato. Mai vendere due volte lo stesso pezzo.

## Identificativi da usare sempre

Ogni capo deve avere:

- SKU unico, anche per pezzo unico/rigenerato.
- Codice breve da dire in video e scrivere in DM: esempio `SSM-MONACO-014`.
- Materiale, colore, taglia reale, misure, condizioni, prezzo, foto, video indossato.
- Luogo fisico attuale: negozio, magazzino, evento/città, cliente in prova.
- Stato: disponibile / riservato fino a ora X / venduto / rimessa a modello.
- Link prodotto e QR per evento/negozio.

Ogni conversazione deve portare nel CRM:

- Canale sorgente: Instagram, TikTok, WhatsApp, sito, negozio, evento.
- Codice sorgente: Reel/città/campagna, esempio `MONACO-INFO`.
- SKU richiesto.
- Lingua, città/paese, taglia.
- Consenso WhatsApp/email e data/ora del consenso.
- Stato lead: nuovo, qualificato, appuntamento, preventivo, riservato, venduto, perso.
- Responsabile umano assegnato.

## ManyChat: regole Instagram

### Consentito e consigliato

- Commento con parola chiave: `INFO`, `PREZZO`, `PRICE`, `PREIS`, `PRECIO`, `PRIX`.
- Risposta a Storia con parola chiave o pulsante.
- DM iniziato dalla persona.
- Pulsanti e risposte rapide per aprire la finestra di conversazione.
- Passaggio a WhatsApp con codice sorgente e SKU.
- Tag automatici: lingua, città, taglia, interesse materiale, evento.

### Limiti da rispettare

- Un solo DM automatico privato per commento, entro 7 giorni.
- Se la persona risponde o tocca un pulsante, si apre una finestra di 24 ore per continuare.
- Se non risponde, niente altri DM promozionali automatici.
- Risposte pubbliche ruotate: almeno 5-8 varianti, mai la stessa frase sotto centinaia di commenti.
- Se chi commenta non segue il profilo, avvisare in pubblico di controllare richieste di messaggio.
- Sempre una via d'uscita verso una persona vera: "Vuoi parlare con il team? Tocca qui".

### Flusso INFO consigliato

1. Reel: "Commenta INFO e ti mando prezzo, taglie e disponibilità".
2. Risposta pubblica ruotata: "Fatto, controlla DM e richieste di messaggio".
3. Primo DM: promessa mantenuta + pulsanti: Prezzo e taglie / Disponibilità in città / Modelli simili.
4. Dopo il tocco: informazioni reali del capo + domanda taglia e città.
5. Se interesse alto: foto/video reali, disponibilità da ERP, appuntamento o WhatsApp.
6. CRM: crea/aggiorna contatto, lead, SKU, sorgente, lingua, taglia, città.
7. ERP: se la persona chiede riserva, blocca il pezzo per un tempo definito, esempio 2 ore o fino a fine evento, con scadenza automatica.
8. Se compra: ERP segna venduto ovunque; ManyChat/CRM inviano conferma, cura del capo, recensione, invito a condividere foto.

## WhatsApp: regole

- Servono opt-in chiaro e registrato prima dei messaggi iniziati dall'azienda.
- Dentro 24 ore dall'ultimo messaggio della cliente: conversazione libera.
- Fuori finestra: solo template approvati Meta, categoria corretta: utility per aggiornamenti richiesti, marketing per promozioni/lanci.
- Template da preparare in italiano, inglese, spagnolo, francese, tedesco:
  - appuntamento confermato;
  - capo riservato fino a ora X;
  - capo di nuovo disponibile;
  - evento nella tua città;
  - spedizione/partenza e consegna;
  - cura e manutenzione dopo acquisto;
  - richiesta recensione/foto cliente.
- Opt-out immediato e sincronizzato CRM/ManyChat/ERP.
- Numero WhatsApp con qualità monitorata: blocchi e segnalazioni abbassano limiti e reputazione.

## TikTok

- Usare TikTok come scoperta: video nativi, hook, commenti, live.
- Portare traffico verso profilo Instagram, sito o WhatsApp solo con CTA chiare e consentite dalla piattaforma.
- Se TikTok Shop è attivo nel paese target: catalogo sincronizzato da ERP, SKU unici, stock in tempo reale, resi e spedizioni chiari.
- Non copiare lo stesso file con watermark Instagram su TikTok e viceversa: esportare pulito e adattare testo/hook alla piattaforma.

## CRM: cosa collegare

Campi minimi:

- Nome, telefono WhatsApp, email, Instagram username, TikTok username.
- Lingua, paese, città, fuso orario.
- Taglia abituale, materiali preferiti, colori, fascia prezzo indicativa solo se dichiarata.
- Storico acquisti, rimesse a modello, appuntamenti, eventi visitati.
- Consensi: WhatsApp marketing, email, SMS, data e fonte.
- Lead score semplice: + punti per commento INFO, risposta taglia/città, click WhatsApp, appuntamento, acquisto passato; - punti per opt-out o nessuna risposta.

Pipeline consigliata:

Nuovo contatto -> Qualificato -> Appuntamento/Prova -> Preventivo/Riserva -> Venduto -> Post-vendita -> Cliente ricorrente / Rimessa a modello.

Automazioni CRM utili:

- Assegnazione automatica per lingua/città.
- Promemoria appuntamento 24 ore e 2 ore prima.
- Follow-up dopo evento entro 24 ore, solo a chi ha dato consenso o ha scritto.
- Capo simile disponibile per taglia/materiale, solo con opt-in.
- Anniversario acquisto e cura pelliccia stagionale.
- Recupero conversazione abbandonata dentro le finestre consentite, senza raffica.

## ERP/inventario: regole critiche

- Stock in tempo reale tra negozio, magazzino, eventi, sito, TikTok Shop.
- Riserva temporanea con scadenza e rilascio automatico.
- Pezzo unico: una sola unità, niente overselling.
- Prezzo unico o regole paese/valuta chiare; tasse, spedizione e resi espliciti.
- Foto e video collegati a SKU, non a cartelle sparse.
- Stato capo rigenerato: prima, lavorazione, dopo, condizioni, garanzia/servizi inclusi.
- Alert interni: capo richiesto molte volte, taglia mancante, città con molte richieste, pezzo fermo da troppo tempo.

## Integrazioni tecniche

- ManyChat External Request/webhook verso CRM o middleware.
- Middleware consigliato se ERP/CRM non parlano direttamente: Make, n8n o integrazione custom via API.
- Ogni webhook deve avere: autenticazione/segreto, idempotenza per non creare duplicati, log errori, retry controllato.
- Deduplica contatti per telefono/email, non solo username social.
- Backup ed export periodico contatti/consensi.
- Permessi utenti separati: chi vede prezzi/costi, chi risponde ai clienti, chi modifica inventario.
- Non condividere password Instagram/TikTok/WhatsApp con strumenti non ufficiali.

## Privacy e fiducia

- GDPR: base giuridica, informativa, consensi separati per marketing, diritto di cancellazione/opt-out.
- Non chiedere dati inutili in DM. Mai password, documenti o dati carta in chat.
- Pagamenti solo su checkout sicuro o POS.
- Dichiarare quando risponde un'automazione e offrire passaggio umano.
- Claim su pellicce reali/rigenerate precisi e verificabili: materiale, provenienza dichiarata, lavorazione, condizioni.

## Metriche da guardare ogni settimana

- Commenti INFO per Reel.
- DM aperti/risposte e tasso di tocco pulsante.
- Taglia+città ricevute.
- Passaggi a WhatsApp.
- Appuntamenti, riserve, vendite per SKU/sorgente/città.
- Tempo medio prima risposta umana.
- Opt-out, blocchi, segnalazioni spam.
- Pezzi richiesti ma non disponibili: è domanda persa da trasformare in produzione/acquisto mirato.

## Errori da evitare

- Automazione attiva su ogni post senza CTA chiara.
- Stessa risposta pubblica identica centinaia di volte.
- DM a chi non ha commentato/scritto.
- Continuare dopo 24 ore senza nuova azione o template corretto.
- Promettere disponibilità senza controllo ERP.
- Lasciare lead caldi senza responsabile umano.
- Misurare solo follower/like invece di richieste qualificate e vendite.
