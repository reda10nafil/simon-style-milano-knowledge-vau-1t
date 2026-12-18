# OpenReply — Inizia qui

Aggiornato: 2026-12-15

**Priorità:** P1 come alternativa mirata, non insieme a ChatbotX sullo stesso trigger

**Ruolo:** Strumento open-source self-hosted specializzato soprattutto in Instagram commento→DM, risposte a Storie/DM, link tracciati, pulsanti, follow gate, log e inbox Instagram.

**Verdetto per Simon Style / Nuovo Brand:** Ottimo se vuoi controllo e una funzione precisa senza una suite enorme. Richiede però hosting, worker sempre attivo, database, Redis, email di accesso e configurazione Meta o provider di connessione.

## Ordine di lettura in questa cartella

1. [[12-piattaforme-e-strumenti/03-openreply/01-configurazione]]
2. [[12-piattaforme-e-strumenti/03-openreply/02-crescita-e-ottimizzazione]]
3. [[12-piattaforme-e-strumenti/03-openreply/03-checklist-metriche-errori]]

## Integrazioni

Instagram → OpenReply → link tracciato/WhatsApp/sito → CRM. Se ChatbotX diventa il sistema principale, OpenReply resta laboratorio/backup o gestisce un account separato, non lo stesso flusso.

## Fonti da ricontrollare prima dell’attivazione

- https://github.com/diwenne/openreply

Collegamenti: [[12-piattaforme-e-strumenti/00-LEGGIMI-ordine-di-lettura]] · [[12-piattaforme-e-strumenti/01-architettura-consigliata]] · [[00-home/Home]]

## Aggiornamento 2026-12-17 (pomeriggio)
Dal report [[10-monitoraggio-quotidiano/2026-12-17-monitoraggio-competitor-crescita]] appendice pomeridiana: follow gate reale via `is_user_follow_business` dopo tap/risposta (finestra 24h; private reply una sola entro 7 giorni), ma upstream "fail open" se lo stato follow non torna: decidere prima dell'installazione. Un solo motore per trigger INFO. Fonte: https://raw.githubusercontent.com/diwennee/openreply/main/README.md

## Aggiornamento 2026-12-18 (sera)
Bug aperto 17/12: con follow gate + opening DM, un rifiuto provider sul prompt "seguici" viene solo loggato, senza retry né traccia in dashboard; la persona resta in silenzio. Prima del collegamento Meta: test con account non-follower (commento INFO → tap → follow → link) e controllo log worker. Non promettere DM immediato garantito. Report: [[10-monitoraggio-quotidiano/2026-12-18-monitoraggio-competitor-crescita]] appendice serale. Fonte: https://github.com/diwennee/openreply/issues/152
