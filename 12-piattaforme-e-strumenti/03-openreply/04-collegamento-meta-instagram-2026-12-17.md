# OpenReply — collegamento Meta/Instagram: piano operativo

Data: 17 dicembre 2026  
Stato: OpenReply installato e verificato in locale su `http://127.0.0.1:3300` (web, worker, PostgreSQL, Redis solo su loopback). Instagram **non** collegato. **Niente ManyChat** (decisione di Red).

## Decisione consigliata in una frase

Per Simon Style conviene **un piccolo VPS europeo sempre attivo con dominio/sottodominio HTTPS** (tutto in un posto: web + worker + PostgreSQL + Redis) oppure **Vercel Pro + Railway**. La VM di Muse va bene per test, non come server pubblico permanente: processi senza supervisore, riavvii possibili, nessun indirizzo HTTPS pubblico stabile.

Attenzione costi: Vercel Hobby è gratuito ma i Termini lo limitano a uso personale/non commerciale; Simon Style è un'attività commerciale, quindi su Vercel serve **Pro (~20 USD/mese)**. Railway Hobby parte da **5 USD/mese** con 5 USD di utilizzo incluso (oltre si paga a consumo). Un VPS europeo tipo Hetzner entry (2 vCPU/4 GB) è nell'ordine di **~4–6 €/mese + IVA** secondo listini recenti non univoci: verificare prezzo e disponibilità al momento dell'ordine. Raccomandazione pratica: **VPS singolo + Docker Compose + reverse proxy HTTPS** = costo più basso, dati in UE, un solo sistema da mantenere; Vercel+Railway = meno manutenzione ma ~25 USD/mese minimi.

## Come funziona il collegamento (verificato da README/docs OpenReply)

1. Una persona commenta la parola chiave (es. INFO) su un Reel/post di @simon_style_milano.
2. Meta invia un webhook HTTPS a OpenReply: `POST https://<dominio>/api/webhook` (campo `comments`; anche `messages` per DM/risposte Storie e pulsante follow-gate).
3. OpenReply mette in coda il lavoro su Redis; il worker invia **una** private reply DM tramite API ufficiale Meta, entro 7 giorni dal commento. Limite Meta documentato: 750 private reply/ora per account; in pratica Instagram può bloccare molto prima (OpenReply suggerisce pacing `COMMENT_DM_MAX_PER_HOUR=90` come partenza prudente).
4. Facoltativo: risposta pubblica sotto il commento.
5. Follow gate facoltativo: il DM chiede di seguire e toccare un pulsante; OpenReply controlla `is_user_follow_business`. **Limite fail-open:** se Instagram non restituisce lo stato follow, OpenReply invia comunque il link per non bloccare un vero follower. Quindi il follow gate aumenta i follow ma non è una serratura garantita al 100%.

Endpoint esatti da registrare in Meta (sostituire `<dominio>`):
- OAuth redirect: `https://<dominio>/api/instagram/callback` (senza slash finale)
- Webhook callback: `https://<dominio>/api/webhook`
- Pagine già incluse in OpenReply: `/privacy`, `/data-deletion`, `/terms` sullo stesso dominio
- Health check: `/api/health` (deve dare worker healthy)

## Variabili Meta richieste (nomi soltanto, mai valori in chat/GitHub)

Percorso Instagram Login:
- `INSTAGRAM_APP_ID` e `INSTAGRAM_APP_SECRET` (dalla sezione Instagram dell'app Meta, non l'App ID Facebook)
- `FACEBOOK_APP_SECRET` (App settings → Basic; serve anche a verificare firme webhook)
- `WEBHOOK_VERIFY_TOKEN` (stringa casuale generata da Muse, da incollare uguale in Meta)
- `META_GRAPH_API_VERSION` (es. v25.0 come in .env.example)

Percorso Unified login (app nuove da ottobre 2026 potrebbero offrire solo questo):
- `META_LOGIN_CONFIG_ID`, `META_APP_ID` (App settings → Basic), `FACEBOOK_APP_SECRET`
- La configurazione deve includere `instagram_basic`, `instagram_manage_messages`, `instagram_manage_comments` (+ `instagram_manage_insights` facoltativo) **e** `business_management` aggiunto tramite prodotto Facebook Login for Business sulla stessa configurazione, altrimenti il token non vede l'account Instagram.

Variabili generali già presenti in locale da riportare identiche in produzione: `NEXTAUTH_URL` (dominio pubblico), `NEXTAUTH_SECRET`, `CRON_SECRET`, `ENCRYPTION_KEY` (identica su web e worker; se cambia, i token vanno ricollegati), `DATABASE_URL`, `REDIS_URL`, email magic link (`RESEND_API_KEY`+`EMAIL_FROM` con dominio verificato, oppure `EMAIL_SERVER` SMTP), `ALLOWED_EMAILS` consigliata per chiudere l'accesso alla dashboard solo a Red/team.

## Requisiti app Meta

- Tipo app: **Business**. Caso d'uso: **Manage messaging and content on Instagram**. Non scegliere Marketing API né Facebook Login generico.
- Account Instagram professionale (Business/Creator): @simon_style_milano lo è già. In Instagram deve essere attivo l'accesso ai messaggi per le app.
- **Tester obbligatorio in sviluppo/Standard Access:** aggiungere `simon_style_milano` tra gli Instagram tester dell'app **e accettare l'invito dentro Instagram** (Impostazioni → App e siti web → Inviti tester). Senza accettazione: errore "Insufficient Developer Role".
- **Pubblicazione (Live) obbligatoria** per ricevere webhook reali: in Development arriva solo il test dalla console. Per pubblicare servono URL privacy, termini e data deletion (pagine già incluse in OpenReply, da personalizzare con dati Simon Style).
- **App Review / Advanced Access:** NON serve se OpenReply è usato solo per i propri account aggiunti come tester. Serve solo per collegare account di terzi non tester; in quel caso Meta chiede giustificazioni per permesso, screencast del flusso reale e di solito **business verification** (documento legale dell'azienda). Per Simon Style si parte senza App Review.
- Permessi Instagram Login: `instagram_business_basic`, `instagram_business_manage_comments`, `instagram_business_manage_messages`.
- Webhook da sottoscrivere: `comments` e `messages`.
- Conversazioni: se in passato un altro strumento DM è stato collegato all'account, in Meta Business Suite → Impostazioni → Integrazioni → Routing conversazioni va dato a OpenReply "Access all conversations" + "Take control of conversations", altrimenti il pulsante del follow gate fallisce con "not the thread owner". Da verificare senza riattivare ManyChat.

## Checklist passo-passo

### Fase 0 — Decisioni di Red (prima di tutto)
- [ ] Hosting: VPS UE singolo (consigliato) oppure Vercel Pro + Railway
- [ ] Dominio/sottodominio pubblico, es. `openreply.<dominio-azienda>` (serve controllo DNS) oppure dominio del provider
- [ ] Email mittente per login dashboard (dominio verificato su Resend o SMTP esistente) e lista `ALLOWED_EMAILS`
- [ ] Parola chiave iniziale e testo DM (es. INFO → link WhatsApp/sito), follow gate sì/no sapendo del fail-open
- [ ] Account Instagram secondario per il test (non @simon_style_milano: i propri commenti vengono ignorati)

### Fase 1 — Muse prepara l'infrastruttura
- [ ] Deploy web+worker+PostgreSQL+Redis con HTTPS, backup e riavvio automatico
- [ ] Variabili ambiente impostate nei secret del provider (mai in chat/GitHub), `ALLOWED_EMAILS` attiva
- [ ] Verifica `/api/health` ok, `/privacy`, `/data-deletion`, `/terms` raggiungibili e personalizzate
- [ ] Pacing prudente attivo (`COMMENT_DM_MAX_PER_HOUR` ~90 o meno all'inizio)

### Fase 2 — Red crea l'app Meta (con Muse che guida passo-passo)
- [ ] developers.facebook.com/apps → crea app Business, email di contatto reale
- [ ] Caso d'uso Instagram messaging/content; verificare se offre Instagram Login o solo Unified login
- [ ] Registrare redirect `https://<dominio>/api/instagram/callback`
- [ ] Webhook `https://<dominio>/api/webhook` + verify token fornito da Muse in modo sicuro; sottoscrivere `comments` e `messages`; inviare test dalla console
- [ ] Aggiungere @simon_style_milano come Instagram tester e accettare l'invito nell'app Instagram
- [ ] Inserire URL privacy/termini/data deletion e pubblicare l'app (Live)
- [ ] Consegnare App ID/Secret a Muse solo tramite inserimento sicuro nei secret dell'hosting, mai in chat

### Fase 3 — Collegamento e test sicuro
- [ ] In OpenReply → Settings → Connect Instagram, autorizzare @simon_style_milano
- [ ] Verificare controllo conversazioni in Business Suite se il pulsante DM non risponde
- [ ] Campagna di prova su un Reel/post con parola chiave `TEST`, DM breve verso WhatsApp, follow gate prima OFF poi ON
- [ ] Da account secondario commentare `TEST`: atteso DM entro pochi minuti, riga SENT in DM Logs, eventuale risposta pubblica
- [ ] Test negativi: commento senza parola chiave (nessun DM), doppio commento (deduplica), non-follower con follow gate
- [ ] Solo dopo test ok: campagna INFO su contenuti reali, monitoraggio log e limiti per alcuni giorni

### Rollback
- Spegnere la campagna in OpenReply (stop immediato nuovi DM) oppure fermare il worker.
- Scollegare Instagram da OpenReply Settings e/o revocare l'app in Instagram → App e siti web.
- In Meta: app riportata in Development o webhook disattivato.
- Nessun impatto su profilo, follower o contenuti: OpenReply non pubblica né modifica il profilo.

## Testi da preparare (privacy / data deletion)

Le pagine incluse in OpenReply sono una base tecnica, non testi legali Simon Style. Prima della pubblicazione vanno personalizzate con: ragione sociale/titolare, contatti (simonstylemilano@gmail.com), finalità (risposta DM a chi commenta una parola chiave), dati trattati (username, ID Instagram, testo commento/DM, log invii, click sui link tracciati), conservazione e cancellazione, fornitori (hosting scelto, Meta), diritti dell'interessato e canale per chiedere cancellazione. La pagina data deletion deve spiegare come richiedere la rimozione e cosa viene cancellato. Consigliata revisione legale/GDPR prima dell'uso su larga scala.

## Limiti da ricordare

- Una sola private reply per commento, entro 7 giorni; conversazione libera solo entro 24 ore dall'ultimo messaggio della persona.
- Rate limit reali Instagram non pubblicati: partire lenti, monitorare blocchi (OpenReply pausa automaticamente in certi casi).
- Follow gate fail-open come sopra.
- Token Instagram Login da rinnovare (refresh automatico via cron se configurato); token Unified login non rinnovabile da OpenReply: ricollegare prima della scadenza mostrata in Settings.
- Dashboard pubblica = proteggere con `ALLOWED_EMAILS` e segreti forti; backup database regolari.

## Fonti

- Repo locale OpenReply: README.md, docs/setup.md, docs/stack.md, META_APP_REVIEW.md, .env.example (letti il 17/12/2026)
- Railway pricing docs: Hobby 5 USD/mese con 5 USD utilizzo incluso — https://docs.railway.com/pricing/plans
- Vercel: Hobby solo uso personale/non commerciale, Pro ~20 USD/mese (verifiche su docs/termini Vercel, dic 2026)
- Prezzi VPS entry UE variabili tra fonti recenti (~4–6 €/mese + IVA): verificare al momento dell'ordine
