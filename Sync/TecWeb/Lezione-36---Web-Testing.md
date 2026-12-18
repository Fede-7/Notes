# Lezione 36 - Web Testing

## Lo stack di un'applicazione web moderna

Le web app moderne sono più del codice che scriviamo: comprendono il nostro codice, il codice di terze parti, il framework, l'ambiente di runtime, il sistema operativo, l'hypervisor e l'hardware. Ogni livello dello stack può essere colpito da vulnerabilità: dal motore di template (per esempio RCE in EJS) al framework (open redirect in Express.js), dal runtime (RCE in PHP e Node), al sistema operativo (vulnerabilità del kernel Linux), fino a hypervisor e hardware (Downfall, Meltdown e Spectre).

Un'app web è sicura quanto l'anello più debole dello stack; di conseguenza:

- prestare attenzione ai **security advisories**;
- usare solo librerie e framework di terze parti **fidati e mantenuti**;
- mantenere **aggiornato** tutto;
- disabilitare ogni servizio non strettamente necessario;
- applicare il **principio del minimo privilegio**: ogni modulo deve poter accedere solo alle informazioni strettamente necessarie al suo scopo.

## Verifica e testing del software

La **verifica del software** è l'insieme delle pratiche volte ad assicurare che un software soddisfi una specifica, con l'obiettivo di individuare difetti o bug prima che il prodotto sia rilasciato:

- **verifica dinamica**: coinvolge l'esecuzione del programma (software testing);
- **verifica statica**: non coinvolge l'esecuzione del programma (code review, analisi statica come la taint analysis);
- **verifica automatizzata**: model checking.

> [!def] Software test
> Un **software test** è una sequenza di azioni progettate per valutare un aspetto o una funzionalità particolare di un software; il software sotto test si chiama **SUT** (Software Under Test).

Un test consiste in genere di tre fasi:

- **Arrange**: garantire che le pre-condizioni richieste siano soddisfatte;
- **Act**: eseguire una o più azioni;
- **Assert**: verificare che il SUT si sia comportato come previsto.

Il testing può essere svolto a livelli diversi:

- **Unit testing**: testa una singola unità, per esempio una classe o un metodo.
- **Integration testing**: verifica che unità diverse lavorino insieme come previsto.
- **System testing**: mira al sistema nel suo complesso, rispetto alla sua specifica.
- **End-to-End (E2E) testing**: considera il SUT dal punto di vista del suo uso finale previsto.

Il testing è fondamentale per individuare il massimo numero possibile di bug prima che raggiungano la produzione, dove possono costare molto cari. Le proporzioni tra i livelli sono rappresentate dalla testing pyramid.

![[b236762afb49023c821135a1a2c8c5bd6901ca746d8cb0a108b2fffc5094c50d.jpg|300]]

## Le sfide del testing delle web app

Le web app, come ogni software, vanno testate adeguatamente per garantire alta qualità, ma presentano sfide particolari:

- nello **unit testing** bisogna gestire codice asincrono e dipendenze da servizi esterni;
- nell'**end-to-end testing** bisogna gestire fragilità (**fragility**) e instabilità (**flakiness**).

## Unit testing in Angular

Angular include tutto il necessario per testare le applicazioni usando **Jasmine**:

- il codice di test è scritto per convenzione nei **file spec** (specification), generati come stub anche dall'Angular CLI;
- i file spec sono in genere collocati nella stessa directory del componente o servizio che testano;
- la convenzione di nome più diffusa aggiunge `.spec` al nome del componente o servizio testato, per esempio `calculator.service.spec.ts`.

I file spec usano `describe` per raggruppare i test, `it` per un singolo test e `expect` per le asserzioni; l'oggetto `TestBed` configura e inietta il servizio da testare:

```ts
beforeEach(() => {
  TestBed.configureTestingModule({});
  service = TestBed.inject(CalculatorService);
});
it('should sum two positive numbers correctly', () => {
  expect(service.sum(42, 58)).toEqual(100);
});
```

Il comando `ng test` compila l'applicazione e lancia il **Karma Test Runner**: Karma raccoglie ogni file spec e lo esegue, producendo anche un report di esecuzione dei test. I servizi si testano nello stesso modo, iniettandoli con `TestBed` e verificando il comportamento dei loro metodi, per esempio che un servizio di autenticazione rifiuti token malformati o scaduti.

### Testing e dipendenze

I servizi e i componenti che testiamo dipendono in genere da altri servizi o componenti: per esempio il `RestBackendService` dipende da `HttpClient`, e il componente `TodoPage` dipende dal `RestBackendService`. In questi scenari lo unit testing diventa più difficile:

- se un componente non mostra i To-do attesi, il difetto può stare nel componente, nel servizio, nel backend REST esterno o in una combinazione di questi;
- in molti casi non si vuole usare unità di codice di produzione reali durante i test: per esempio un `TemperatureService` che restituisce la temperatura attuale invocando un'API REST esterna renderebbe impossibile testare cosa succede quando la temperatura scende sotto zero.

### Testing in isolamento e Test Doubles

I buoni unit test devono testare un'unità di codice **in isolamento**: l'esito non deve dipendere da unità di codice esterne.

> [!def] Test Double
> I **Test Doubles** sono sostituti degli oggetti di produzione, tipicamente usati nei test: al posto del vero `TemperatureService` si usa un doppio che restituisce sempre una temperatura fissa.

Il meccanismo della **Dependency Injection** è un supporto prezioso per usare i Test Doubles: durante i test si configura l'injector per risolvere le dipendenze usando i doppì al posto delle implementazioni reali. Scrivere i doppì da zero richiede comunque parecchio sforzo, perché implica molto codice ripetitivo (boilerplate); per fortuna i framework di testing offrono supporto, e Jasmine per esempio supporta le **Spies**.

> [!def] Spy
> Una **Spy** è un test double che può fare il mock di qualunque funzione.

Le Spy di Jasmine si creano con `jasmine.createSpyObj`, che crea una Spy di un servizio simulando i suoi metodi e configurando i valori restituiti:

```ts
restBackendSpy = jasmine.createSpyObj('RestBackendService', ['getTodos']);
restBackendSpy.getTodos.and.returnValue(of(todos));
```

Se si usa la Spy al posto del vero `RestBackendService`, il test non dipende né dal servizio né dall'API REST esterna. Nel test di un componente si assegna la Spy alla proprietà del componente e si verifica il comportamento del DOM renderizzato:

```ts
component.restService = restBackendSpy;
component.fetchTodos();
fixture.detectChanges();
const list = fixture.debugElement.query(By.css('ul'));
expect(list.nativeElement.textContent).toContain('foo');
```

### Code coverage

Si possono calcolare facilmente le metriche di **code coverage**, un possibile indicatore di quanto bene è stato testato il codice: il comando `ng test --no-watch --code-coverage` genera un report HTML nella directory `coverage`, dove si può ispezionare ogni file separatamente e vedere quali righe di codice sono state coperte dai test. Le metriche misurano la copertura di statement, branch, funzioni e righe di codice.

## End-to-End testing

L'obiettivo dell'**E2E testing** è testare il sistema come un tuttuno, dal punto di vista dei suoi utenti finali previsti: ogni test replica un flusso d'uso realistico, interagendo con le interfacce esterne del sistema come farebbero gli utenti finali.

### E2E per API REST e per applicazioni web

Quando l'app web è un'**API REST**, gli endpoint REST sono l'interfaccia esterna e gli utenti finali sono altri programmi che inviano richieste HTTP: i test E2E devono inviare richieste HTTP e verificare che le risposte siano corrette secondo la specifica. Per esempio, uno scenario di login di successo invia una POST a `/auth` con le credenziali, verifica che la risposta abbia status `200 OK`, che il valore restituito sia un JSON con un campo `token` e che questo sia un token JWT valido.

Quando l'app web è un'applicazione tradizionale o una SPA, le pagine web sono l'interfaccia esterna e gli utenti finali sono persone che usano un browser: i test devono interagire con le pagine e verificare che cambino correttamente in seguito all'interazione; si parla in questo caso di **E2E web tests**. Per esempio, uno scenario di login di successo visita la pagina di login, inserisce username e password nei campi, clicca il pulsante Login, e verifica che l'utente sia reindirizzato alla homepage e che la navbar contenga il saluto all'utente.

### Passi di un test E2E

Che sia svolto manualmente o in modo automatizzato, un test E2E segue in pratica questo pseudocodice:

```python
execute(test suite):
  for each test scenario in test suite:
    for each step in test scenario:
      select the element to interact with
      interact with it (click, fill, check a property, ...)
```

### Testing manuale o automatizzato

L'E2E testing può essere svolto manualmente o essere automatizzato:

- **Testing manuale**: ai tester umani viene dato uno script con una lista dettagliata di passi da seguire per replicare gli scenari utente, riportando eventuali problemi; non richiede conoscenze di programmazione.
- **Limiti del testing manuale**: è un'attività dispendiosa, noiosa e soggetta a errori, non scala bene e va ripetuta per ogni nuova release dell'app, su tutti i browser principali e su dispositivi diversi.
- **Testing automatizzato**: i tester sviluppano software di test (test suite) che simulano automaticamente gli scenari utente, rieseguibili più volte con poco sforzo aggiuntivo; richiede conoscenze di programmazione e testing e costi iniziali più alti.
- **Limiti del testing automatizzato**: il codice di test va mantenuto, cioè aggiornato man mano che l'app web evolve, e i test possono essere flaky o fragili.

### Test E2E web automatizzati

I test E2E web automatizzati sono essenzialmente codice di test che sfrutta librerie dedicate per controllare da remoto un browser: navigare verso URL e individuare e interagire con gli elementi delle pagine. Grazie a queste librerie, il codice di test può simulare le interazioni utente con un'app web; le stesse librerie sono utili anche per altri compiti, come lo **scraping** (estrarre dati dai siti web) e il **crawling** (navigare i siti web).

### Strategie di localizzazione degli elementi

Individuare (selezionare) gli elementi con cui interagire è una parte cruciale dell'E2E web testing; esistono tre approcci principali (locator strategies):

- **Coordinate assolute**: identificano gli elementi in base alle coordinate dello schermo, per esempio `click(200, 300)`.
- **Visual-based locators**: identificano gli elementi in base al loro aspetto, usando algoritmi di image matching; strumenti come SikuliX permettono di scrivere test E2E con locator visivi.
- **Layout-based locators**: identificano gli elementi in base alle proprietà di layout, per esempio usando selettori CSS, come `click(".item button.buy")`.

### Fragilità

I test E2E web sono spesso **fragili** rispetto all'evoluzione dell'app: anche modifiche minori all'app o all'ambiente di test possono rompere i locator, che di conseguenza diventano incapaci di interagire con gli elementi corretti; riparare i locator rotti richiede una manutenzione dispendiosa. Per esempio un locator a coordinate smette di puntare al pulsante Login se cambia il layout, un locator visuale smette di riconoscere il pulsante se cambia il suo aspetto, e un locator CSS come `.form button:first-of-type` clicca per errore un nuovo pulsante aggiunto nel form prima del Login.

Un buon locator non deve essere né troppo generico né troppo specifico: se troppo generico può facilmente selezionare un elemento diverso da quello inteso, se troppo specifico anche modifiche minori lo rompono; l'esperienza conta molto nel progettare locator robusti. I locator basati su coordinate sono i più fragili; quelli visual-based sono robusti rispetto ai cambi di layout ma fragili rispetto ai cambi di aspetto; quelli layout-based sono robusti rispetto ai cambi puramente visivi ma più fragili rispetto ai cambi di layout, e sono i più usati in pratica.

### Flakiness

I test E2E web tendono a essere **flaky**, cioè a comportarsi in modo incoerente: lo stesso test può passare o fallire in modo intermittente a condizioni identiche, cioè senza cambiamenti all'app web o al test. Questa imprevedibilità è spesso causata dal non-determinismo legato ai tempi di caricamento o al recupero dei dati: a volte una risorsa esterna impiega più tempo a restituire i dati da visualizzare e il test prova ad accedere a elementi non ancora renderizzati, generando errori (element not found). Il flakiness si può mitigare usando adeguate **strategie di attesa**.

### Isolamento dei test

I test E2E web dovrebbero girare in isolamento:

- nessun **carry-over** dei fallimenti: un test che fallisce non influenza i test successivi;
- l'ordine di esecuzione non conta: i test possono essere eseguiti in parallelo;
- ogni test è eseguibile in modo indipendente, il che facilita il debug.

L'isolamento E2E si raggiunge in due modi: partire da zero, facendo girare ogni test in un ambiente nuovo e pulito, oppure ripulire e azzerare l'ambiente tra un test e l'altro.

### Strumenti

| Strumento | Anno | Caratteristiche |
|---|---|---|
| Selenium | 2009 | Cross-browser |
| Cypress | 2014 | Cross-browser |
| Puppeteer (Google) | 2017 | Orientato a Chrome |
| Playwright (Microsoft) | 2020 | Cross-browser |

## Playwright

> [!def] Playwright
> **Playwright** è un framework open source di automazione del browser e di testing, sviluppato da Microsoft e rilasciato il 31 gennaio 2020: cross-browser e cross-platform, con approccio event-driven e asincrono, scritto in TypeScript.

Le API sono disponibili in TypeScript, JavaScript, C#, Java e Python; Playwright risulta più diffuso di Selenium, Puppeteer e Cypress, con maggiore interesse e tassi di retention. L'installazione più comune avvia un nuovo progetto con `npm init playwright@latest`.

### Scrivere ed eseguire i test

I test Playwright si scrivono in TypeScript: i test sono definiti con la funzione `test()`, che riceve come input un titolo e una funzione di test asincrona contenente il codice; Playwright fornisce API per controllare da remoto i browser, individuare gli elementi nelle pagine e interagire con loro.

```ts
import { test, expect } from '@playwright/test';
test('has title', async ({ page }) => {
  await page.goto('https://playwright.dev/');
  await expect(page).toHaveTitle(/Playwright/);
});
```

Per impostazione predefinita i test sono eseguiti su `chromium` (motore Blink), `firefox` (motore Gecko) e `webkit` (il motore usato da Safari e dai dispositivi Apple); Playwright può anche emulare browser tablet e mobile, e le piattaforme su cui i test sono eseguiti si configurano nel file `playwright.config.ts`.

### Isolamento e fixture in Playwright

Playwright realizza l'isolamento partendo da zero: i test sono eseguiti in un ambiente pulito, non influenzato dai test precedenti, ovvero ogni test gira in un ambiente browser nuovo di zecca, con propri `localStorage`, `sessionStorage` e cookie. Questo si ottiene usando un nuovo **BrowserContext** per ogni test, pensabile come un profilo simile alla navigazione in incognito.

L'ambiente di ogni test è definito usando i **Test Fixtures**: in genere Playwright crea un nuovo BrowserContext per ogni test e fornisce una `Page` predefinita in quel contesto, pensabile come un'astrazione di un tab in un browser nuovo; l'argomento `{ page }` passato alla funzione di test dice a Playwright di preparare la fixture della Page, cioè creare il BrowserContext e una Page in quel contesto.

### Le tre parti di un test E2E

Tre parti sono cruciali nella scrittura di test E2E automatizzati: individuare gli elementi, eseguire azioni, asserire lo stato rispetto alle attese.

**Individuare gli elementi.** Playwright supporta diversi modi per individuare gli elementi: per contenuto testuale (`getByText`), per etichetta di un controllo di form (`getByLabel`), per placeholder (`getByPlaceholder`), per testo alternativo di solito di un'immagine (`getByAltText`), per attributo title (`getByTitle`) e per `data-testid` (`getByTestId`); è anche possibile usare locator CSS e XPath con `page.locator`.

**Eseguire azioni.** Una volta individuato l'elemento voluto, è possibile interagire con esso a livello di codice invocando il metodo adeguato sull'elemento localizzato:

```js
page.locator("#input").clear();
page.locator("#input").fill("Foo");
page.locator("#checkbox").check();
page.locator("#select-course").selectOption("web technologies");
page.locator("#button").click();
```

**Asserire lo stato.** Una volta individuato l'elemento voluto, si possono eseguire asserzioni di test su di esso chiamando `expect(valore o locator)` seguito da un matcher che riflette l'asserzione voluta:

```js
expect(page.locator("#foo")).toBeDisabled();
expect(page.locator("#foo")).toContainText("foo");
expect(page.locator("#foo")).toHaveClass("bar");
expect(page.locator("#foo")).toBeVisible();
```

### Capture and Replay

Scrivere i test a mano è un compito dispendioso: gli approcci **Capture and Replay (C&R)** permettono di generare automaticamente il codice dei test E2E "registrando" (capturing) le interazioni utente, così i tester possono creare facilmente test E2E rieseguibili semplicemente interagendo con l'app web. Essendo generato automaticamente, il codice C&R può essere subottimale rispetto a fragilità o flakiness, ma resta utilizzabile come punto di partenza. Playwright supporta C&R attraverso la funzionalità **Test Generator**: il modo più semplice è l'estensione Playwright per VS Code, con il comando Record new del tab Testing; dopo l'avvio della registrazione appare una finestra del browser in cui si interagisce come farebbe un utente finale, e Playwright cattura tutte le interazioni generando il codice necessario a replicarle, con euristiche integrate che determinano i migliori locator.

```ts
test('should login with correct credentials', async ({ page }) => {
  await page.goto('http://localhost:4200/home');
  await page.getByRole('link', { name: 'Login' }).click();
  await page.getByPlaceholder('Your username').fill('luigi');
  await expect(page.locator('#navbar-default')).toContainText('Welcome, luigi');
});
```