# n8n, Make e integrazioni — 1. Configurazione

Aggiornato: 2026-12-15

## Obiettivo della configurazione

Webhook, API, sincronizzazione CRM/ERP/e-commerce, notifiche, arricchimento lead, report e automazioni tra strumenti.

## Passaggi

- Mappa eventi: nuovo lead, INFO, appuntamento, riserva, vendita, spedizione, recensione, errore pubblicazione.
- Ogni workflow: trigger, validazione, idempotenza, deduplica, retry, log, alert, proprietario e procedura manuale.
- Credenziali in vault/secret manager, permessi minimi, ambienti test/produzione separati e backup workflow.
- Chiavi univoche: contact_id, SKU, order_id, source_code; mai affidarsi solo a username social.
- Documenta ogni integrazione nel vault con input, output, errori e come spegnerla.

## Controllo prima di andare live

- Proprietario account e responsabile operativo nominati.
- 2FA, ruoli minimi e recupero account verificati.
- Test con account/contatto controllato completato.
- Link, UTM/codice sorgente, lingua, CTA e passaggio umano funzionanti.
- Errori, log, alert e procedura manuale conosciuti.
- Nessun conflitto con altri strumenti sullo stesso account, trigger, numero o inventario.

Successivo: [[12-piattaforme-e-strumenti/18-n8n-make-integrazioni/02-crescita-e-ottimizzazione]]
