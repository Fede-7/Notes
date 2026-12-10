# 0002 - Autenticazione con sessioni o con JWT

- Stato: proposta (da confermare con il team)
- Data: 2026-11-20
- Decisori: team SideQuest

## Contesto

L'identity service deve autenticare gli utenti di una web app, usata da browser su PC e smartphone.
Il codice attuale contiene entrambi i meccanismi: JWT firmati con RS256 e un provider di sessione (`SessionAuth`).
Oggi il login emette solo JWT, quindi il percorso di sessione non viene mai attivato.

Non sono previsti, al momento, altri servizi o app native che debbano verificare i token in modo indipendente.

## Decisione proposta

Usare **sessioni server-side con cookie `httpOnly`**, e rimuovere JWT e JWKS.

- Il cookie di sessione è `httpOnly`, `Secure` e `SameSite` configurati, quindi non è leggibile da JavaScript.
- La sessione è salvata nello store (database o Redis), e il logout o la sospensione di un utente la invalidano subito.
- Frontend e backend stanno sullo stesso dominio, oppure su sottodomini dello stesso dominio.

## Alternative considerate

- **JWT con refresh token**: adatto se servono app native o più servizi che verificano i token. Richiede rotazione dei refresh token, revoca e una gestione più complessa.
- **Mantenere entrambi**: due percorsi di autenticazione paralleli, più difficili da testare e da mantenere.

## Condizioni che farebbero cambiare la decisione

- Esistono app native iOS o Android che non usano il browser.
- Altri servizi devono validare i token senza chiamare l'identity service.
- Il frontend passa a un dominio completamente diverso, con più complessità su CORS e cookie.

## Conseguenze

+ Revoca immediata di sessioni e accessi.
+ Nessuna gestione di scadenze e refresh lato client.
+ Il percorso di sessione già presente nel codice viene riutilizzato.
- Lo store delle sessioni richiede infrastruttura condivisa se il servizio gira su più istanze.
- Serve un meccanismo di protezione CSRF per le richieste che modificano dati.
- Le decisioni su JWT e JWKS nel codice attuale vanno completate: vanno rimossi, oppure mantenuti con un motivo esplicito.
