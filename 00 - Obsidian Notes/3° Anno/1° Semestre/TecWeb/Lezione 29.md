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

### Login component

Il login usa un form reattivo con validatori: `Validators.required` su username e password, più `Validators.minLength(4)` e `Validators.maxLength(16)` sulla password.

Il metodo di login controlla la validità del form e, in caso positivo, chiama il servizio REST iscrivendosi all'Observable della risposta: la callback `next` aggiorna il token nell'AuthService, la callback `error` segnala credenziali non valide, e la callback `complete` dà il benvenuto e naviga verso la lista dei to-do.

Il template mostra gli errori di input solo quando servono, usando la sintassi di control flow `@if` per verificare ad esempio gli errori `required` e `minlength` del controllo password.

### Auth service

L'AuthService mantiene lo stato di autenticazione in uno signal scrivibile, contenente user, token e flag isAuthenticated, con i valori iniziali letti da `localStorage` e verificati sulla scadenza del token.

I valori user, token e isAuthenticated sono esposti come computed signal che derivano dallo stato.

Un effect tiene allineati i dati con `localStorage`: salva token e user quando non sono null e li rimuove altrimenti.

### Servizio REST e interceptor

Il RestBackendService incapsula le chiamate HTTP verso il backend, ad esempio il POST di login verso l'endpoint di autenticazione, usando `HttpClient` iniettato nel costruttore e opzioni con header `Content-Type: application/json`.

L'auth interceptor aggiunge a ogni richiesta in uscita l'header di autorizzazione con il token, clonando la richiesta con `request.clone()` e impostando `Authorization` con il prefisso `Bearer`, per poi proseguire con `next(request)` verso gli eventuali interceptor successivi.

### Componenti della pagina To-do

La pagina dei to-do usa un form reattivo per creare nuovi elementi e gestisce il fetch della lista all'inizializzazione, oltre alla creazione e alla cancellazione.

Ogni singolo to-do è visualizzato da un componente separato `<app-todo-item>`, al quale l'elemento da mostrare è passato come proprietà, e che può anche emettere eventi di cancellazione.

Nel template la lista itera sui to-do con `@for`, usando `track item.id` e il blocco `@empty` per il caso di lista vuota.

Il componente `TodoItemComponent` dichiara l'input `todoItem` con `@Input({ required: true})` e l'output `delete` con `@Output()` ed `EventEmitter`.