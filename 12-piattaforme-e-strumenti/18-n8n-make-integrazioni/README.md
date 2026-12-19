# n8n, Make e integrazioni — Inizia qui

Aggiornato: 2026-12-15

**Priorità:** P2 — collante tecnico dopo processi chiari

**Ruolo:** Webhook, API, sincronizzazione CRM/ERP/e-commerce, notifiche, arricchimento lead, report e automazioni tra strumenti.

**Verdetto per Simon Style / Nuovo Brand:** Potente ma da introdurre dopo aver definito dati e responsabilità. n8n self-hosted dà controllo; Make è rapido ma con costi/limiti e dati in cloud.

## Ordine di lettura in questa cartella

1. [[12-piattaforme-e-strumenti/18-n8n-make-integrazioni/01-configurazione]]
2. [[12-piattaforme-e-strumenti/18-n8n-make-integrazioni/02-crescita-e-ottimizzazione]]
3. [[12-piattaforme-e-strumenti/18-n8n-make-integrazioni/03-checklist-metriche-errori]]

## Integrazioni

Postiz/ChatbotX/OpenReply/Chatwoot/e-commerce/CRM/ERP/email/Trustpilot tramite API/webhook.

## Fonti da ricontrollare prima dell’attivazione

- https://docs.n8n.io/integrations/builtin/trigger-nodes/n8n-nodes-base.whatsapptrigger

Collegamenti: [[12-piattaforme-e-strumenti/00-LEGGIMI-ordine-di-lettura]] · [[12-piattaforme-e-strumenti/01-architettura-consigliata]] · [[00-home/Home]]

## Aggiornamento 2026-12-19
Report: [[10-monitoraggio-quotidiano/2026-12-19-monitoraggio-competitor-crescita]]
- n8n v3 stabile default dal 1/12/2026, upgrade irreversibile, Docker richiesto, nodi legacy rimossi; CVE 10/12, versioni corrette per ramo (fonti secondarie, verificare release ufficiali prima di installare/aggiornare).
- Make: 12 modelli GPT-5/o3 spenti 11/12/2026; audit scenari/modelli prima di collegare lead.
- Regola Simon: n8n/Make solo back-office/report/CRM, mai secondo ascoltatore webhook Instagram/WhatsApp sullo stesso trigger di OpenReply/ChatbotX/Chatwoot; registro trigger→motore→proprietario, backup + chiave cifratura, webhook autenticati.
