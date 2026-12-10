# Lezione 31 Automated Unit Testing e jUnit

## Automated Unit Testing

> [!def] Automated unit testing
> **Codice in grado di stressare i metodi pubblici di una classe**, applicato isolatamente a una unità (classe) di un sistema software, con l'obiettivo fondamentale di rilevare errori di logica e dati nel modulo.

Le motivazioni sono che si riduce la complessità concentrandosi su una sola unit, e che ê più facile correggere i bug perché poche componenti sono coinvolte.

Gli obiettivi del unit testing sono:

- Avere prova che le classi funzionino correttamente.
- Se c'era un bug, avere prova che non si presenti di nuovo.
- Se si cambia il codice, avere prova di non aver rotto nulla.
- Se qualcosa si rompe, saperlo il più presto possibile.
- Se qualcosa si rompe, sapere di preciso cosa: un test fallito è la forma definitiva di bug report.

## Lo scaffolding

Per eseguire test case su una unit (classe) è necessario che questa sia isolata dal resto del sistema: nel unit test la classe in esame si sostituisce con i suoi dependencies, mentre le classi senza relazione restano fuori dal contesto di test.

> [!def] Scaffolding
> **Test driver + test stub/mock**: l'ambiente creato per l'esecuzione dei test, composto dalle parti mancanti del sistema.

```mermaid
graph LR
  T[Test Driver] --> CUT[Class in focus]
  CUT --> S[Stub / Mock per le dipendenze]
```

- **Driver (modulo guida)**: deve simulare l'ambiente chiamante e occuparsi dell'inizializzazione dell'ambiente non locale del modulo in esame; il framework xUnit serve per la creazione dei driver.
- **Stub (moduli fittizi)**: hanno la stessa interfaccia delle componenti simulate ma sono privi di implementazioni significative; la forma più evoluta sono i **mock objects**.

Lo scaffolding è estremamente importante per il test di unità e integrazione, ma può richiedere un grosso sforzo programmativo; uno scaffolding buono è un passo importante per un test di regressione efficiente. La sua generazione può essere parzialmente automatizzata a partire dalle specifiche: esistono pacchetti software dedicati come JUnit, NUnit, PHPUnit.

### Stub vs Mock

> [!def] Stub
> **Oggetto «finto» che sostituisce una dipendenza con un comportamento statico e predefinito**: fornisce dati di ritorno semplici per far proseguire il test, senza verificare le interazioni.

> [!def] Mock
> **Oggetto più complesso che, oltre a fornire risposte, verifica le interazioni** (quali metodi sono stati chiamati e con quali parametri): serve a testare il comportamento e le collaborazioni tra oggetti, e viene generato automaticamente da framework come Mockito.

Stub e mock sono due strategie per risolvere le dipendenze. L'implementazione di un test stub non è semplice: deve fornire la stessa API del metodo della componente simulata e ritornare un valore di tipo conforme alla signature. Se l'interfaccia di una componente cambia, anche il test driver e il test stub corrispondenti devono cambiare. Non sempre basta uno stub che restituisca lo stesso valore.

## Organizzazione del codice con jUnit

- **NON mettere nelle stesse directory codice di produzione e codice di test**.
- Con gli strumenti di build automatica, creare una gerarchia per il codice di produzione e una gerarchia gemella per il codice di test.
- La gerarchia del codice di test va esclusa dalla build finale.

```text
progetto-junit/
├── pom.xml            # configurazione Maven (o build.gradle)
└── src/
    ├── main/
    │   └ java/com/esempio/Calcolatrice.java
    └── test/
        └ java/com/esempio/CalcolatriceTest.java
```

La cartella `target/` raccoglie i file compilati e i report generati.

## Unit testing e dipendenze

Per ottenere feedback rapido e test affidabili bisogna **rimuovere il non-determinismo**: serve controllo totale sulle condizioni. Le fonti di non-determinismo sono randomness, tempo, file system, network, databases e multi-threading; le dipendenze ai componenti non-deterministici vanno rimosse.

```cs
double GetPrice(int productId)
{
  using (SqlConnection conn = new SqlConnection(...))
  {
    conn.Open();
    double price = ReadPriceFromDb(conn, productId);
    if (DateTime.Now.DayOfWeek == DayOfWeek.Wednesday)
      price *= 0.95;  // Wednesday discount
    return price;
  }
}
```

Il metodo dipende da un database reale e da `DateTime.Now`: non è deterministico né isolato, quindi non è testabile come unità.

## Progettare per il testing

Il riporto delle dipendenze va reso esplicito: tutte le dipendenze sono passate in esplicito nei parametri del costruttore, dei metodi o nelle properties; se non viene passata, non si deve usare.

> [!warning] Dipendenze nascoste
> Fare attenzione alle **hidden dependencies**: metodi statici (come `DateTime.Now`), singletons e l'operatore `new`. L'unico posto dove le cose vengono «new-ate» deve essere una factory class o un factory method, che non viene testato come unità.

Il design si rifà così alla dipendenza astratta: la classe che usa una dipendenza la riceve da fuori, via interfaccia, invece di istanziarla internamente.

```java
class Traveler {
  Vehicle v;
  public void setV(Vehicle v) { this.v = v; }
  void startJourney() { v.move(); }
}
interface Vehicle { void move(); }
```

Nella versione problematica invece `Traveler` conteneva direttamente `Car c = new Car()`, rendendo impossibile sostituire la dipendenza in test.