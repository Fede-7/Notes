# Lezione 29 Angular To-do List

## Il decoratore @Service

Prima di Angular 22 i servizi si dichiaravano con `@Injectable`, e la proprietà `providedIn: 'root'` determinava dove il servizio veniva automaticamente fornito, rendendolo disponibile ovunque nell'app tramite il root injector.

A partire da Angular 22 `@Injectable` resta supportato e non è deprecato, ma i servizi si possono dichiarare anche con il nuovo decoratore `@Service`, che comunica in modo più esplicito il ruolo architetturale di un servizio.

```ts
import { Service } from '@angular/core';
@Service()
export class CalculatorService {
  sum(x: number, y: number): number { return x + y; }
}
```

### Provisioning automatico e ciclo di vita

Una classe dichiarata con `@Service()` acquisisce di default le seguenti proprietà.

- **Registrazione**: di default una classe con `@Service()` è registrata nel root injector, senza necessità di registrazione manuale in un array `providers`.
- **Singleton**: un'istanza condivisa è disponibile in tutta l'applicazione di default.
- **Lazy instantiation**: l'istanza viene creata quando viene richiesta per la prima volta.
- **Tree-shakability**: i servizi inutilizzati possono essere rimossi dal bundle di produzione.

Per default il comando `ng generate service` usa `@Service`, mentre serve l'opzione `--injectable` per autogenerare un `@Injectable()`.

### Confronto tra @Service e @Injectable

| Feature | `@Injectable()` | `@Service()` |
|---|---|---|
| Root provisioning di default | No | Yes |
| Singleton al livello root | Con providedIn: 'root' | Di default |
| Funzione inject() | Yes | Yes |
| DI via costruttore | Yes | No |

## L'app To-do List in Angular

L'app To-do List viene implementata come SPA moderna, usando un backend REST esistente e aggiungendo sopra di esso un frontend Angular 22.

L'app segue lo schema tipico di una SPA Angular: routing con guard di autenticazione sulle rotte riservate, login con form reattivi e validatori, servizi per lo stato di autenticazione e per le chiamate REST, e un interceptor per il token.

### Rotte

Le rotte associano path a componenti con i rispettivi titoli, e le rotte riservate aggiungono la proprietà `canActivate` con il guard di autenticazione.

```ts
{
  path: "todos",
  component: TodoPageComponent,
  title: "To-do List",
  canActivate: [authGuard]
}
```

I path possono anche essere parametrici, come `todos/:id`, per la vista di dettaglio di un singolo to-do.

### AuthGuard

Il guard di autenticazione verifica lo stato di autenticazione e, se l'utente non è autorizzato, mostra un avviso e restituisce un `UrlTree` verso la pagina di login.

```ts
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  if (authService.isUserAuthenticated()) return true;
  return router.parseUrl("/login");
};
```

### Signup component

Il form di registrazione è un form reattivo associato a un `FormGroup` il cui submit è gestito con `(ngSubmit)` verso il metodo `handleSignup`.

Gli errori di validazione si legano dallo stato del form, ad esempio `signupForm.controls.pass.errors` per i campi user e pass; controllando l'errore specifico si possono mostrare messaggi mirati per ogni validator, come `required`, `minlength` e `maxlength` sulla password.

> [!info] Flag submitted
> I messaggi di errore sono condizionati anche al flag `submitted`: senza questo controllo l'utente vedrebbe gli errori appena caricata la pagina, prima ancora di aver compilato i campi.

Va anche considerato dove viene mostrato il messaggio di errore.

> [!warning] Toast e posizione degli errori
> Un toast con il ToastrService si mostra dalla logica del componente, ad esempio nel gestore del submit, e non dal template, perché il contenitore dei toast è esterno al Router; mostrare l'errore lontano dal campo in cui si verifica non è però un'ottima pratica, perché l'utente deve rimappare a ritroso l'errore sul componente.

### Signup component

Il form di registrazione è un form reattivo associato a un `FormGroup` il cui submit è gestito con `(ngSubmit)` verso il metodo `handleSignup`.

Gli errori di validazione si legano dallo stato del form, ad esempio `signupForm.controls.pass.errors` per i campi user e pass; controllando l'errore specifico si possono mostrare messaggi mirati per ogni validator, come `required`, `minlength` e `maxlength` sulla password.

> [!info] Flag submitted
> I messaggi di errore sono condizionati anche al flag `submitted`: senza questo controllo l'utente vedrebbe gli errori appena caricata la pagina, prima ancora di aver compilato i campi.

Va anche considerato dove viene mostrato il messaggio di errore.

> [!warning] Toast e posizione degli errori
> Un toast con il ToastrService si mostra dalla logica del componente, ad esempio nel gestore del submit, e non dal template, perché il contenitore dei toast è esterno al Router; mostrare l'errore lontano dal campo in cui si verifica non è però un'ottima pratica, perché l'utente deve rimappare a ritroso l'errore sul componente.

### Login component

Il login usa un form reattivo con validatori: `Validators.required` su username e password, più `Validators.minLength(4)` e `Validators.maxLength(16)` sulla password.

Il metodo di login controlla la validità del form e, in caso positivo, chiama il servizio REST iscrivendosi all'Observable della risposta: la callback `next` aggiorna il token nell'AuthService, la callback `error` segnala credenziali non valide, e la callback `complete` dà il benvenuto e naviga verso la lista dei to-do.

Il template mostra gli errori di input solo quando servono, usando la sintassi di control flow `@if` per verificare ad esempio gli errori `required` e `minlength` del controllo password.

### Auth service

L'AuthService mantiene lo stato di autenticazione in uno signal scrivibile, contenente user, token e flag isAuthenticated, con i valori iniziali letti da `localStorage` e verificati sulla scadenza del token.

> [!warning] Verifica del token lato client
> Il metodo `verifyToken` controlla soltanto la scadenza del token: la validità della firma non si può verificare lato frontend, perché il secret finirebbe nel bundle distribuito e chiunque potrebbe falsificare le richieste; la verifica della firma è responsabilità del backend.

I valori user, token e isAuthenticated sono esposti come computed signal che derivano dallo stato, e ogni volta che lo stato cambia i signal derivati si aggiornano automaticamente.

Il metodo `updateToken` riceve la stringa JWT dal backend, la decodifica con una libreria apposita, legge il payload ed estrae il nome utente; aggiorna poi lo stato di autenticazione impostando user, token e l'esito di `verifyToken`, e la propagazione reattiva aggiorna i signal derivati e l'effect.

Un effect, definito nel costruttore del servizio, tiene allineati i dati con `localStorage`: salva token e user quando non sono null e li rimuove altrimenti.

> [!info] Revoca dei token
> Un backend non può invalidare un singolo token con firma valida senza cambiare il secret, che invaliderebbe tutti i token: la revoca richiede un elenco di token revocati, che rende il backend non più stateless perché la lista andrebbe condivisa tra tutte le sue copie.

### Logout component

Il componente di logout non ha un template proprio, perché di fatto fa sempre un redirect: al momento della creazione, in `ngOnInit`, controlla se l'utente è autenticato; se non lo è mostra un avviso e rimanda alla home, altrimenti invoca il metodo `logout()` dell'AuthService e fa il redirect.

Il metodo `logout()` azzera lo stato di autenticazione impostando i campi dello signal a null: grazie alla programmazione reattiva i computed signal si aggiornano da soli e l'effect svuota in `localStorage` i campi corrispondenti, senza dover aggiornare nulla a mano.

### Servizio REST e interceptor

Il RestBackendService incapsula le chiamate HTTP verso il backend, ad esempio il POST di login verso l'endpoint di autenticazione, usando `HttpClient` iniettato nel costruttore e opzioni con header `Content-Type: application/json`, applicate uniformemente a tutte le richieste in uscita.

La richiesta POST è parametrica rispetto al tipo di risposta e restituisce direttamente l'Observable prodotto da `http.post`, che il chiamante può gestire con `subscribe` come qualsiasi altro Observable.

L'auth interceptor aggiunge a ogni richiesta in uscita l'header di autorizzazione con il token, clonando la richiesta con `request.clone()` e impostando `Authorization` con il prefisso `Bearer`, per poi proseguire con `next(request)` verso gli eventuali interceptor successivi.

### Componenti della pagina To-do

La pagina dei to-do usa un form reattivo per creare nuovi elementi e gestisce il fetch della lista all'inizializzazione, oltre alla creazione e alla cancellazione.

Ogni singolo to-do è visualizzato da un componente separato `<app-todo-item>`, al quale l'elemento da mostrare è passato come proprietà, e che può anche emettere eventi di cancellazione.

Nel template la lista itera sui to-do con `@for`, usando `track item.id` e il blocco `@empty` per il caso di lista vuota.

Il componente `TodoItemComponent` dichiara l'input `todoItem` con `@Input({ required: true})` e l'output `delete` con `@Output()` ed `EventEmitter`.
