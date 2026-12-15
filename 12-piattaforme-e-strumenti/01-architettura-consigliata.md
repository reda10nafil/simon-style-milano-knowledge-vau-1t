# Architettura consigliata

## Principio

Un solo proprietario per ogni funzione. Gli strumenti possono collaborare, ma non devono rispondere, pubblicare o aggiornare stock in duplicato.

## Flusso contenuti

Libreria asset master → Postiz → varianti native per Instagram, TikTok, YouTube, Pinterest, Threads, LinkedIn, Google Business, Telegram.

- Il contenuto nasce da clienti reali, laboratorio, eventi e pezzi unici.
- Postiz programma e organizza; persone controllano qualità, commenti e DM.
- Ogni pubblicazione ha codice sorgente, SKU/evento/città/lingua e URL registrato.

## Flusso conversazioni

Commento/DM/Storia → **un solo** motore per account e trigger: ChatbotX **oppure** OpenReply **oppure** ManyChat.

- ChatbotX: scelta completa per automazioni, AI, pipeline e più canali.
- OpenReply: scelta mirata/self-hosted per Instagram commento→DM e link tracciati.
- ManyChat: resta finché il sostituto non supera test controllato.
- Mai due motori sullo stesso account/parola chiave: rischio DM duplicati, conflitti di proprietà conversazione e dati sporchi.

## Flusso supporto umano

Sito/email/ordini/reclami → Chatwoot → agente umano → CRM/ERP.

- Chatwoot è help desk e help center.
- Se ChatbotX gestisce Instagram/WhatsApp marketing, Chatwoot non deve rispondere in parallelo agli stessi thread senza routing esplicito.
- Possibile divisione: ChatbotX qualifica lead social; Chatwoot gestisce sito, email, ordini, resi e casi complessi.

## Fonte di verità

- **ERP/inventario:** SKU, prezzo, stato, luogo, riserva, vendita.
- **CRM:** persona, consensi, lingua, paese/città, taglia, sorgente, pipeline, responsabile.
- **E-commerce:** ordine, pagamento, spedizione, reso.
- **ChatbotX/OpenReply/Chatwoot:** conversazioni e automazioni, non inventario definitivo.
- **Postiz:** calendario e pubblicazione, non CRM.
- **Vault/GitHub:** conoscenza e procedure, mai password/token/dati clienti sensibili.

## Dati minimi che devono viaggiare

`contact_id`, nome, telefono/email se consentiti, username social, lingua, paese/città, taglia, SKU, source_code, campagna/contenuto, consenso marketing, stato lead, responsabile umano, prossimo passo.

## Integrazioni

n8n/Make/API/webhook collegano Postiz, ChatbotX/OpenReply, Chatwoot, CRM, ERP, e-commerce, email e recensioni. Ogni workflow deve avere idempotenza, deduplica, log, alert e spegnimento manuale.

Collegamenti: [[12-piattaforme-e-strumenti/00-LEGGIMI-ordine-di-lettura]] · [[12-piattaforme-e-strumenti/02-confronto-postiz-chatbotx-openreply-chatwoot]] · [[03-automazioni-crm-erp/Automazioni CRM ERP]]
