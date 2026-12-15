# OpenReply — 1. Configurazione

Aggiornato: 2026-12-15

## Obiettivo della configurazione

Strumento open-source self-hosted specializzato soprattutto in Instagram commento→DM, risposte a Storie/DM, link tracciati, pulsanti, follow gate, log e inbox Instagram.

## Passaggi

- Decidi connessione diretta Meta o provider supportato; verifica permessi, revisione app, webhook comments/messages e proprietà della conversazione in Meta Business Suite.
- Installa web app e worker separati, PostgreSQL, Redis, dominio HTTPS, email transazionale, backup, log, monitoraggio e aggiornamenti.
- Collega account Instagram professionale e testa con un secondo account: commento keyword, DM, risposta pubblica, pulsanti, link e log.
- Disconnetti o disattiva ManyChat/ChatbotX sullo stesso account/trigger prima del test per evitare DM duplicati e conflitti di thread owner.
- Configura campagne per Reel/prodotto/città/lingua, risposte pubbliche ruotate, due link massimo con UTM/codice sorgente e follow gate solo se non crea attrito eccessivo.
- Imposta rate limit conservativo, coda, retry, alert se il worker si ferma e procedura manuale di emergenza durante contenuti virali.
- Esporta o sincronizza lead e click verso CRM tramite API/webhook/n8n; OpenReply da solo non deve diventare l’archivio clienti definitivo.

## Controllo prima di andare live

- Proprietario account e responsabile operativo nominati.
- 2FA, ruoli minimi e recupero account verificati.
- Test con account/contatto controllato completato.
- Link, UTM/codice sorgente, lingua, CTA e passaggio umano funzionanti.
- Errori, log, alert e procedura manuale conosciuti.
- Nessun conflitto con altri strumenti sullo stesso account, trigger, numero o inventario.

Successivo: [[12-piattaforme-e-strumenti/03-openreply/02-crescita-e-ottimizzazione]]
