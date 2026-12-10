
## Frontend: MVVM in React

```
apps/web/src/
├── app/                              # bootstrap, router, provider globali
│   ├── main.tsx
│   ├── router.tsx
│   └── providers.tsx                 # QueryClient, sessione
├── pages/                            # VIEW a livello di route: compone le view delle feature
│   ├── sign-in-page.tsx
│   ├── sign-up-page.tsx
│   ├── verify-email-page.tsx
│   └── home-page.tsx
├── features/
│   ├── auth/
│   │   ├── model/                    # MODEL: chiamate HTTP e tipi, nessuna logica di UI
│   │   │   ├── auth.api.ts           # signIn, signUp, verifyEmail
│   │   │   └── auth.api.test.ts      # verifica che le risposte rispettino i contratti
│   │   ├── viewmodel/                # VIEWMODEL: stato e azioni per la UI
│   │   │   ├── use-sign-in.ts        # useQuery/useMutation + stato di errore e caricamento
│   │   │   ├── use-sign-up.ts
│   │   │   ├── use-session.ts
│   │   │   └── use-sign-in.test.tsx
│   │   └── view/                     # VIEW: solo rendering e interazione
│   │       ├── sign-in-form.tsx
│   │       ├── sign-up-form.tsx
│   │       └── sign-in-form.test.tsx
│   ├── home/
│   │   ├── model/
│   │   ├── viewmodel/
│   │   └── view/
│   └── users-admin/                  # (futuro) gestione utenti per ADMIN
├── shared/
│   ├── api/
│   │   ├── http-client.ts            # fetch con base URL, credenziali, gestione errori
│   │   └── api-error.ts
│   ├── ui/                           # componenti generici (Button, Input)
│   ├── lib/
│   └── config/
│       └── env.ts                    # variabili VITE_* validate
├── test/
│   ├── setup.ts
│   ├── msw/
│   │   ├── server.ts
│   │   └── handlers.ts               # risposte finte tipizzate con i contratti
│   └── render.tsx
└── styles/
```

**Regole del client**

- **View** (`view/`) riceve dati e callback dal ViewModel e non chiama mai `fetch` o le API.
- **ViewModel** (`viewmodel/`) è l'unico posto che usa il Model e restituisce al componente stato e azioni. È qui che vivono `useQuery` e `useMutation`.
- **Model** (`model/`) non conosce React. Contiene le chiamate HTTP, che usano i tipi e gli schemi di `packages/contracts`.
- **`pages/`** è la View di più alto livello: sceglie quali feature mostrare nella route, senza logica.

Un esempio di flusso del login: `SignInForm` (View) chiama `useSignIn()` (ViewModel), che chiama `authApi.signIn()` (Model), il quale invia `POST /auth/sign-in` con il corpo validato da `signInSchema`.

## Backend: MVC in NestJS

```
apps/identity-service/src/
├── main.ts
├── app.module.ts
├── config/
│   ├── configuration.ts
│   └── env.schema.ts
├── common/                           # codice trasversale, senza logica di funzionalità
│   ├── guards/
│   │   ├── session-auth.guard.ts
│   │   └── roles.guard.ts
│   ├── decorators/
│   ├── filters/
│   │   └── domain-exception.filter.ts
│   └── errors/
│       └── domain.errors.ts
├── auth/                             # una cartella per funzionalità
│   ├── auth.module.ts
│   ├── auth.controller.ts            # C: riceve HTTP, valida con i contratti, restituisce la risposta
│   ├── auth.service.ts               # logica: registrazione, login, verifica
│   └── dto/                          # V: forma dei dati di ingresso e uscita
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts           # delete-user protetto da ADMIN
│   ├── users.service.ts
│   ├── users.repository.ts           # M: accesso ai dati
│   └── user.model.ts                 # M: tipo User e regole
├── email-verification/
│   ├── email-verification.module.ts
│   ├── email-verification.controller.ts
│   └── email-verification.service.ts
├── health/
│   └── health.controller.ts
└── infrastructure/                   # adattatori verso l'esterno
    ├── prisma/
    ├── mail/
    └── session/
```

**Regole del server**

- **Controller** riceve la richiesta, la valida con gli schemi di `contracts`, chiama il service e restituisce la risposta. Non contiene logica di business.
- **Service** contiene la logica della funzionalità.
- **Repository e model** parlano con il database e definiscono i tipi interni. Non vengono mai esposti direttamente al client.
- **DTO** derivano dai contratti, così la forma della risposta è sempre quella concordata.

## Il punto di contatto: `packages/contracts`

È l'unico codice condiviso, ed è quello che tiene allineati i due lati:

```
packages/contracts/src/
├── auth/
│   ├── sign-up.schema.ts
│   ├── sign-in.schema.ts
│   └── auth-response.ts
├── users/
│   └── user.schema.ts
└── errors/
    └── api-error.ts
```

Il server usa gli schemi per validare le richieste in ingresso. Il client li usa per validare i form e per tipizzare il Model. Se un campo cambia, il compilatore segnala l'errore su entrambi i lati.

## Test

| Livello | Cosa testare | Strumento |
|---|---|---|
| Contracts | Schemi Zod: casi validi e non validi | Vitest |
| Server, service | Logica con repository mockato | Vitest + @nestjs/testing |
| Server, controller | Richieste HTTP reali, validazione, codici di stato | Vitest + supertest + Testcontainers |
| Client, Model | Risposte MSW conformi ai contratti | Vitest + MSW |
| Client, ViewModel | Stato, errori, caricamento, azioni | Vitest + renderHook |
| Client, View | Interazione dell'utente con il form | Testing Library |
| Browser (futuro) | Flussi completi | Playwright |

Il test più utile che il vostro setup rende possibile è quello dei **contratti sulle risposte MSW**: i mock del client vengono validati con gli stessi schemi del server. Così un mock non può diventare diverso dal backend senza che il test fallisca.

## Documentazione

``` txt
# 0001 - Client in MVVM, server in MVC

- Stato: accettata
- Data: 2026-11-20
- Decisori: team

## Contesto
Il client è una web app React con molta logica di stato e validazione dei form.
Il server è un'API NestJS che espone endpoint HTTP.

## Decisione
- Client: MVVM. View nei componenti, ViewModel negli hook, Model nelle chiamate API.
- Server: MVC per funzionalità. Controller, service, repository.
- I due lati condividono solo `packages/contracts`.

## Conseguenze
+ Ogni lato usa il pattern naturale per il proprio framework.
+ I contratti condivisi evitano disallineamenti.
- Il team deve conoscere due pattern diversi.
- Serve disciplina nelle regole di dipendenza, altrimenti i confini si erodono.

```