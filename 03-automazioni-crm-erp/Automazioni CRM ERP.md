# Automazioni CRM ERP

Collegamenti: [[00-home/Home]] · [[04-ecommerce-sito/E-commerce e sito]] · [[07-meta/Ecosistema Meta]] · [[06-tiktok/Ecosistema TikTok]]

## Architettura
Instagram/TikTok/sito/negozio/evento → ManyChat → webhook/API → CRM → ERP/inventario → e-commerce/POS/WhatsApp.

## Regole
- ERP unica fonte di verità per SKU, pezzo unico, taglia, luogo, prezzo, stato.
- Riserva temporanea con scadenza e rilascio automatico.
- CRM: contatto, lingua, città/paese, taglia, SKU, sorgente, consensi, pipeline, responsabile umano.
- ManyChat: un DM automatico per commento INFO; finestra 24h solo dopo risposta/pulsante; risposte pubbliche ruotate.
- WhatsApp: opt-in registrato, template approvati fuori finestra 24h, opt-out immediato.
- Webhook con segreto, idempotenza, log errori, deduplica per telefono/email.
- Passaggio umano sempre disponibile.

## Da evitare
Password condivise con bot non ufficiali, dati carta/documenti in chat, promozioni senza consenso, lead caldi senza responsabile, stock non sincronizzato.

Documenti: [[03-automazioni-crm-erp/automazioni-manychat-crm-erp-omnicanale]] · [[03-automazioni-crm-erp/flusso-manychat-info-pronto]]
