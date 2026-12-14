# Lezione 27 Angular

## Il framework Angular

> [!def] Frontend framework
> Un frontend framework è un insieme predefinito di componenti software, strumenti e best practice che funge da fondazione per lo sviluppo di Single Page Applications.

Angular è uno dei frontend framework più diffusi, soprattutto in Italia e per le applicazioni enterprise; è sviluppato da Google, la versione 2.0 è uscita nel 2016 e la versione 22, ultimo major release, è uscita a giugno 2026.

Le caratteristiche distintive di Angular includono:

- **Batteries included**: è un framework opinionated e completo, che include ad esempio meccanismi di dependency injection e routing, riducendo la decision fatigue e garantendo coerenza tra i progetti.
- **Developer tooling**: forte attenzione al tooling e alla produttività degli sviluppatori.
- **Migration support**: tooling dedicato per assistere gli sviluppatori nella migrazione verso versioni più nuove.
- **Best practices**: impone best practice fin dall'inizio e impone TypeScript.

L'installazione usa la CLI con `npm install -g @angular/cli@22`; un nuovo progetto si crea con `ng new angular-app --style=scss --routing --ssr=false` e si esegue con `ng serve`, che genera il bundle, abilita la watch mode sulle modifiche ai file e serve l'app su `http://localhost:4200/`.

Come ambiente di sviluppo si usa Visual Studio Code, e un passo opzionale ma raccomandato per migliorare l'esperienza è installare l'estensione Angular Language Service.

## Componenti

> [!def] Componente Angular
> I componenti sono i mattoni delle app Angular: ogni componente è responsabile di definire la funzione e l'aspetto di un elemento attraverso il proprio codice, cioè stato, business logic ed eventi, il proprio layout HTML e il proprio stile CSS.

In Angular un componente può contenere altri componenti, e si può pensare a un'app Angular come a un albero di componenti.

Un componente è una classe TypeScript, standalone di default, annotata con metadati passati come oggetto al decoratore `@Component`, che specificano tra le altre cose il layout HTML e gli stili CSS o Sass del componente.

```ts
@Component({
  selector: 'app-root',
  template: "<h1>Hello, Angular!</h1>",
  styles: "h1 {color: #570082;}",
})
export class App {}
```

### Il selector

Il `selector` dice ad Angular dove rendere il componente: Angular crea un'istanza del componente per ogni elemento HTML corrispondente, ad esempio rendendo il componente `App` dentro gli elementi `<app-root>`.

### Template e stili esterni

Template e stili possono essere specificati anche in file separati, con percorsi relativi alla posizione della classe TypeScript, usando `templateUrl` e `styleUrl` al posto di `template` e `styles`.

### Stato e interpolazione

Le espressioni dentro `{{ }}` nei template Angular vengono valutate, e il risultato, convertito in stringa, viene reso nel template.

```ts
@Component({
  template: "<h1>Hello {{name.toUpperCase()}}!</h1>",
})
export class App {
  name = 'Web Technologies';
}
```

### Stato con signals

> [!def] Signal
> I signal avvolgono valori e notificano ad Angular quando cambiano; Angular tiene traccia dei signal letti nei template, cosa particolarmente utile con OnPush, lo strategy di default in Angular 22.

Si creano con `signal()`, si leggono chiamandoli come funzioni e si modificano con `set()` o `update()`.

```ts
const counter = signal(0);
counter(); // leggi il valore
counter.set(10); // imposta un nuovo valore
counter.update(n => n + 1); // aggiorna il valore
```

## Composizione di componenti

Nuovi componenti si creano con la CLI tramite `ng generate component counter`, che genera il boilerplate: il file del template HTML, i test, la classe TypeScript e il file di stili.

Per usare un componente dentro un altro si importa la sua classe e la si aggiunge alla proprietà `imports` dei metadati del decoratore, per poi usare il suo selector nel template, ad esempio `<app-counter />`.

### Gestione degli eventi

In Angular gli eventi sono collegati ai gestori con la sintassi tra parentesi tonde.

Per assegnare un gestore all'evento `click` di un button si scrive `<button (click)="increment()">Click me</button>`, dove `increment()` è ad esempio un metodo del componente.

## Control flow nei template

I template Angular supportano il rendering condizionale di parti del template e l'iterazione su più elementi rendendo la stessa porzione di template per ognuno, con la sintassi `@if`/`@else` e `@for`; prima di Angular 17 si usavano le direttive `ngIf` e `ngFor`.

- **@if e @else**: rendono condizionalmente parti del template, come distinguere `time` da `times` in base al numero di click.
- **@for**: itera su una collezione con la clausola `track` per identificare gli elementi, e il blocco `@empty` viene renderizzato quando la collezione è vuota.

```html
@for(ts of clickTimestamps(); track ts){
  <li>{{ts}}</li>
} @empty {
  <li>Button has never been clicked!</li>
}
```

## Comunicazione tra componenti

I componenti a volte hanno bisogno di condividere dati con altri componenti: un componente padre passa informazioni ai figli, ad esempio per configurarne il comportamento o per passare dati da visualizzare, oppure un figlio comunica al padre che si è verificato un evento.

In Angular questi schemi di comunicazione si implementano con le funzioni `input()` e `output()`.

### input() e property binding

La funzione `input()` dichiara un signal read-only fornito dal padre, con valore predefinito opzionale; il padre passa i dati al figlio impostando una proprietà sull'elemento HTML del figlio.

```ts
export class Counter {
  readonly buttonText = input("Click me");
}
```

Il property binding permette di impostare dinamicamente valori per proprietà del DOM e input di componenti nei template, legandoli a proprietà del componente corrente; il nome della proprietà o dell'input da legare si specifica tra parentesi quadre, e il valore è un'espressione del template.

```html
<app-counter [buttonText]="btnMsg"/>
<img [src]="imageUrl"/>
```

Se l'attributo `[buttonText]` viene rimosso dall'elemento figlio, il bottone mostra il valore predefinito «Click me».

> [!warning] Property binding e interpolazione
> L'interpolazione di template valuta l'espressione fornita e converte il risultato in stringa, quindi per passare un oggetto o un array come proprietà di un elemento serve il property binding, non l'interpolazione.

Questo schema di comunicazione padre-figlio è molto diffuso nei frontend framework; in altri framework, come React e Vue, si implementa con le Props.

### output()

Per creare un canale di comunicazione tra un figlio e il suo padre si usa la funzione `output()` su una proprietà di classe, che restituisce un `OutputEmitterRef` e non un signal; per inviare un evento sul canale il figlio invoca il metodo `emit()` sull'output reference.

```ts
readonly counterClickedTenTimes = output<number>();
// nel metodo increment():
if(this.counter() % 10 === 0)
  this.counterClickedTenTimes.emit(this.counter());
```

Il padre reagisce agli eventi del canale di comunicazione definendo un gestore di eventi come al solito, ad esempio `(counterClickedTenTimes)="addClicks($event)"`.

## Routing

Le Single Page Applications devono gestire il client-side routing, e Angular include un Router che supporta gli sviluppatori in questo compito.

> [!def] Angular Router
> Il Router abilita la navigazione tra le diverse viste interpretando l'URL come un'istruzione per cambiare la vista.

Le app Angular create con `ng new --routing` hanno il routing configurato e pronto all'uso.

### Setup del Router

Nel file `main.ts`, entry point dell'app Angular, si carica il componente radice tramite `bootstrapApplication`, fornendo l'oggetto di configurazione definito in `app.config.ts`.

L'oggetto `appConfig`, di tipo `ApplicationConfig`, usa la funzione `provideRouter()`, che riceve come input la descrizione delle rotte applicative di tipo `Routes` e imposta i provider necessari al funzionamento del Router.

L'oggetto `Routes` è definito in `app.routes.ts` ed è un array di Route: la proprietà `path` è l'URL associato alla rotta, `title` è il titolo della pagina HTML e `component` è il componente da rendere.

### RouterOutlet

Il componente `RouterOutlet` analizza l'URL corrente e rende al proprio posto il componente associato al path corrispondente; il template del componente radice contiene quindi la navigazione e l'elemento `<router-outlet></router-outlet>`.

### RouterLink

> [!error] Link tradizionali
> Un link tradizionale con attributo `href` causa una nuova richiesta HTTP e il reload dell'app, vanificando lo scopo stesso di una Single Page Application.

Per navigare correttamente tra le viste di una SPA Angular si usa la direttiva `RouterLink` sugli elementi che innescano la navigazione, ad esempio `<a routerLink="/counter">Counter</a>`, che innescano il Router e caricano le diverse viste senza ricaricare la pagina.

Se un utente inserisce manualmente un URL come `localhost:4200/counter`, il reload risultante porta comunque il Router a rendere correttamente il componente.

### RouterLinkActive

La direttiva `RouterLinkActive` applica classi CSS ai link che corrispondono alla rotta corrente, per indicare la pagina attiva e permettere di evidenziarla con lo stile, ad esempio in grassetto.

Si importa da `@angular/router` e si aggiunge agli import del componente, e con l'opzione `[routerLinkActiveOptions]="{exact: true}"` il match sulla rotta radice richiede l'uguaglianza esatta del path.