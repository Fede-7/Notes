# Lezione 28 Angular Part II

## Form

I form sono in molti casi il modo preferito di ottenere input dall'utente, e in Angular si possono gestire in tre modi.

- **Template-driven forms**: le associazioni tra dati del componente e form sono definite implicitamente, tramite direttive nel template.
- **Reactive forms**: le associazioni tra dati del componente e form sono definite esplicitamente nel componente.
- **Signal forms**: il form è costruito attorno a un modello dati basato su signal, con accesso reattivo a valori dei campi, validazione e stato del form, stabile in Angular 22.

### Template-driven forms

La direttiva `[(ngModel)]="pass"` specifica che il valore di un campo del form è legato a una proprietà del componente, come `pass`.

```html
<input id="usr" name="usr" [(ngModel)]="user"/>
<input id="pwd" name="pwd" type="password" [(ngModel)]="pass"/>
```

Mentre si digita nell'input i dati del componente vengono aggiornati automaticamente, e il template si aggiorna a sua volta; se una proprietà del componente cambia, anche il campo di input corrispondente si aggiorna automaticamente.

> [!info] Banana in a box
> La notazione `[()]` è nota come «banana in a box» e rappresenta un two-way binding, cioè property binding ed event binding insieme.

### Reactive forms

L'approccio reattivo definisce il form nel componente con `FormGroup` e `FormControl`, dove l'argomento del `FormControl` è il valore iniziale; nel template il form si collega con `[formGroup]` e i campi con `formControlName`.

```ts
loginForm = new FormGroup({
  user: new FormControl(''),
  pass: new FormControl('')
});
```

### Signal forms

I Signal Forms sono stati introdotti in Angular 21 e sono stabili dalla versione 22: i dati del form sono rappresentati da uno signal scrivibile.

- **form()**: la funzione `form()` crea la struttura del form a partire dal modello dati.
- **FormField**: i campi del form si legano agli elementi HTML con la direttiva `FormField`.
- **Sincronizzazione**: Angular sincronizza automaticamente il modello dati e i campi di input corrispondenti.

### Submission

La sottomissione del form si gestisce con l'evento `ngSubmit`, ad esempio `<form [formGroup]="loginForm" (ngSubmit)="onSubmit()">`.

## Servizi e dependency injection

Le classi nel software dovrebbero fare una cosa sola e farla bene, il che aumenta modularità e riusabilità; i componenti Angular dovrebbero essere responsabili solo di abilitare l'esperienza utente, cioè template, stili e logica che media tra vista e logica applicativa.

> [!def] Servizio
> Un servizio è una classe che fornisce funzionalità utilizzabili in più parti dell'applicazione, non associata direttamente all'esperienza utente: niente template, niente stili, solo logica invocabile quando serve.

I servizi sono ideali per compiti come fetching di dati da una REST API, logging e validazione di dati, tipicamente richiesti in diverse parti dell'applicazione.

### Dependency injection

> [!def] Dependency injection
> La DI è il pattern con cui Angular rende facile per il codice applicativo ottenere istanze delle sue dipendenze, come i servizi di cui ha bisogno; l'obiettivo è separare la costruzione delle dipendenze dal loro uso, migliorando il disaccoppiamento.

Nel sistema DI di Angular esistono due ruoli: il dependency consumer, cioè il codice che si scrive, e il dependency provider, generalmente gestito da Angular.

Il decoratore `@Injectable` marca una classe come qualcosa che può essere iniettato in un componente come dipendenza; la proprietà `providedIn: 'root'` la rende disponibile ovunque nell'app tramite il root injector.

Le dipendenze si istanziano con la funzione `inject()` o dichiarandole nei costruttori delle classi.

```ts
export class HomePageComponent {
  private calculatorService = inject(CalculatorService);
  sum = this.calculatorService.sum(1234, 4321);
}
```

## Controllo dell'accesso alle rotte

Un compito comune nella gestione del routing è garantire che solo utenti autorizzati accedano a certe rotte, e con l'Angular Router si ottiene con i Route Guards.

> [!def] Route Guard
> Un Route Guard è una funzione invocata da Angular per determinare se all'utente è permesso eseguire certe operazioni, come `canActivate`, `canMatch`, `canLoad` o `canDeactivate`, su una rotta.

I guard si specificano come proprietà degli oggetti Route; per una stessa rotta si possono specificare più guard, che Angular esegue in parallelo, e l'azione si può compiere solo se tutti i guard restituiscono true.

Un guard si genera con `ng generate guard authorization`, scegliendo il tipo desiderato come `CanActivate`.

Le funzioni guard possono restituire:

- **true**: il guard è soddisfatto e la navigazione può procedere.
- **false**: il guard non è soddisfatto e l'azione non può essere eseguita.
- **UrlTree**: il Router deve fare un redirect a quell'URL.

> [!warning] Redirect con più guard
> Quando sono impostati più guard bisogna sempre restituire un `UrlTree` per fare redirect e non usare direttamente il metodo `Router.navigate()`: quando più guard sono eseguiti in parallelo, se due di loro fanno redirect possono verificarsi race conditions.

## HttpClient e interceptor

### HttpClient

Angular fornisce un'API per eseguire richieste HTTP, implementata nella classe servizio `HttpClient`, che va configurata usando la dependency injection con la funzione dedicata `provideHttpClient()` in `app.config.ts`.

`HttpClient` si istanzia poi come dipendenza di servizi e componenti, ad esempio con `inject()` o dichiarandolo in un costruttore, e fornisce metodi corrispondenti ai diversi verbi HTTP.

### Observable e RxJS

Ogni metodo di `HttpClient` restituisce un Observable dalla libreria RxJS, la Reactive Extensions Library for JavaScript, che Angular usa per gestire molte operazioni asincrone.

> [!info] Promise e Observable
> Le Promise possono risolvere o rigettare una sola volta, emettendo asincronamente un singolo valore o errore; gli Observable possono emettere asincronamente più valori nel tempo.

Gli Observable offrono una flessibilità maggiore rispetto alle Promise, ad esempio gestire i retry di richieste HTTP, emettere un primo valore parziale o riprovare dopo un certo intervallo; questo spiega la scelta di Angular, anche se usare le Promise resta possibile purché le subscription vengano chiuse.

Gli Observable offrono una flessibilità maggiore rispetto alle Promise, ad esempio gestire i retry di richieste HTTP, emettere un primo valore parziale o riprovare dopo un certo intervallo; questo spiega la scelta di Angular, anche se usare le Promise resta possibile purché le subscription vengano chiuse.

Come con le Promise, per reagire agli eventi occorre fornire callback, e si fa iscrivendosi all'Observable con `subscribe`.

- **next**: eseguita quando l'Observable emette un valore.
- **error**: eseguita quando l'Observable emette un errore.
- **complete**: eseguita quando l'Observable ha finito di emettere valori.

L'argomento passato al costruttore `Observable` è la funzione da eseguire alla subscription, che riceve un subscriber e usa `next`, `error` e `complete`.

```ts
const observable = new Observable<number>((subscriber) => {
  let num = Math.random();
  if (num < 0.5) { subscriber.next(num); subscriber.complete(); }
  else { subscriber.error(new Error(`Unlucky! ${num}`)); }
});
```

> [!warning] Errori e completamento
> Gli errori sono considerati completamenti: quando si verifica un errore il metodo `complete()` non viene chiamato.

Un'altra differenza rispetto alle Promise riguarda il momento in cui parte il codice dell'Observable.

> [!info] Esecuzione dell'executor
> A differenza dell'executor di una Promise, che viene eseguito immediatamente alla creazione della Promise, la funzione passata al costruttore `Observable` viene eseguita solo quando qualcuno effettua la subscription; l'oggetto passato a `subscribe` è il subscriber, con i metodi `next`, `error` e `complete`.

> [!warning] Subscription non completate
> Se `complete()` non viene invocato, il subscriber non vedrà mai l'esecuzione del completamento e l'Observable continua ad aspettare, potendo emettere ancora valori: gli Observable vanno quindi chiusi esplicitamente.

Un'altra differenza rispetto alle Promise riguarda il momento in cui parte il codice dell'Observable.

> [!info] Esecuzione dell'executor
> A differenza dell'executor di una Promise, che viene eseguito immediatamente alla creazione della Promise, la funzione passata al costruttore `Observable` viene eseguita solo quando qualcuno effettua la subscription; l'oggetto passato a `subscribe` è il subscriber, con i metodi `next`, `error` e `complete`.

> [!warning] Subscription non completate
> Se `complete()` non viene invocato, il subscriber non vedrà mai l'esecuzione del completamento e l'Observable continua ad aspettare, potendo emettere ancora valori: gli Observable vanno quindi chiusi esplicitamente.

### Interceptor

Gli interceptor sono una forma di middleware supportata da HttpClient, stesso concetto dei middleware di Express ma applicati alle richieste in uscita; sono funzioni che ricevono come input la `HttpRequest` in uscita corrente e una funzione `next` che rappresenta il passo successivo nella catena di interceptor.

```ts
function log(req: HttpRequest, next: HttpHandlerFn): Observable {
  console.log(req.url);
  return next(req);
}
```

Gli interceptor possono essere usati per aggiungere header di autenticazione alle richieste, come token JWT, per cachare le risposte per un periodo di tempo o per fare logging delle richieste in uscita; gli interceptor da usare si dichiarano configurando HttpClient con `withInterceptors([loggingInterceptor, authInterceptor])`.

La configurazione dei provider di HttpClient permette anche `withFetch()` per usare la Fetch API al posto di XMLHttpRequest, che è il default nella versione 22.

## Change detection

> [!def] Change detection
> Il change detection è il meccanismo con cui Angular mantiene il DOM sincronizzato con lo stato dell'applicazione, e deve determinare quando eseguire il change detection e quali componenti controllare.

Controllare solo i componenti rilevanti è la chiave per buone prestazioni.

Storicamente Angular si affidava alla libreria Zone.js per rilevare le operazioni asincrone che potevano potenzialmente modificare lo stato applicativo; a partire dalla versione 21 il change detection zoneless è abilitato di default, e Angular si affida a notifiche esplicite per schedulare il change detection.

Le notifiche possono provenire da:

- **Signal**: aggiornamenti ai signal consumati nei template.
- **Eventi**: esecuzione dei gestori di eventi del template.
- **Input**: modifiche agli input dei componenti.
- **Richieste esplicite**: richieste esplicite di eseguire il change detection.

Angular supporta due principali strategie di change detection per i componenti:

- **Eager**: il componente viene controllato ogni volta che il traversal del change detection lo raggiunge.
- **OnPush**: il componente viene aggiornato solo quando certe condizioni sono soddisfatte, come ricevere nuovi input o cambi ai signal consumati nel suo template; è la strategia di default a partire da Angular 22, e permette ad Angular di saltare i sottoalberi di componenti che non richiedono aggiornamenti.

## Signals

I signal, introdotti in Angular 17, tracciano granularmente come e dove lo stato è usato in tutta l'applicazione, permettendo ad Angular di ottimizzare ulteriormente gli aggiornamenti del rendering.

Si possono pensare ai signal come a variabili che notificano anche i consumatori interessati quando il loro valore cambia; sono un modo per ottenere programmazione reattiva, forma di programmazione dichiarativa basata sull'elaborazione asincrona di eventi.

Usare i signal permette ad Angular di evitare verifiche di change detection non necessarie e di aggiornare solo le parti del DOM che cambiano.

### Signal scrivibili e computed

I signal possono essere writeable o read-only; quelli scrivibili si creano con la funzione `signal()` passando un valore iniziale, e forniscono un'API per aggiornare il proprio valore.

- **.set()**: imposta un nuovo valore.
- **.update()**: calcola un nuovo valore a partire da quello precedente.

> [!def] Computed signal
> Un computed signal è un signal read-only che deriva il proprio valore da altri signal, definito con la funzione `computed()` e una funzione di derivazione; Angular lo tiene aggiornato automaticamente in modo reattivo.

Usare `set()` o `update()` su un computed signal produce un errore.

### Effects

I signal notificano i consumatori interessati quando cambiano.

> [!def] Effect
> Un effect è una funzione che viene eseguita ogni volta che cambiano dei signal, creata con la funzione `effect()`; gli effect vengono eseguiti sempre almeno una volta e, quando girano, tengono traccia di ogni signal che leggono.

Ogni volta che uno di questi signal cambia, l'effect viene eseguito di nuovo.

```ts
effect(() => {
  console.log(`Count value changed: ${this.count()}`);
});
```
