# Lezione 29 Unit Testing con JUnit, Hamcrest e Mockito

## Unit testing

**Software verification**: come aumentare la fiducia che il software funzioni come previsto? Due strade:

- **Static verification**: nessuna esecuzione di codice; code review, ispezioni con checklist, static analysis.
- **Dynamic verification**: testing.

**Il V-Model** lega ogni fase di design a un livello di test: Requirement Analysis → Acceptance Tests, System Specification → System Tests, Architecture Design → Integration Tests, Module Design → Unit Tests.

I livelli di testing:

- **Unit testing**: testa una singola unità (una classe o un metodo).
- **Integration testing**: verifica che più unità lavorino insieme come previsto.
- **System testing**: considera il sistema nel complesso, rispetto alla specifica.
- **Acceptance testing** (End-to-End, E2E): il prodotto è accettabile per la consegna?

```mermaid
graph TB
  A[Unit testing] --> B[Integration testing] --> C[System testing] --> D[Acceptance testing]
```

> [!info] Testing pyramid
> **Modello sano di distribuzione dei test**: molti unit test alla base, poi integration, poi pochi system/E2E in cima. L'anti-pattern opposto è il **testing ice-cream cone**, con troppi test E2E e pochi unit test.

> [!def] Unit testing
> **Metodo con cui unità individuali di codice sorgente sono testate per verificare che funzionino come previsto.** In OO l'unità è di solito una classe, negli approcci procedurali e funzionali può essere una singola funzione: è il team di sviluppo a decidere cosa sia sensato considerare unità.

I test si organizzano in **test case** (verificano un certo comportamento di una singola unità) e **test suite** (gruppi di test case relativi a comportamenti collegati).

Le ragioni per fare unit test: early error detection, supporto alla manutenzione (evita regressioni), design migliore, aiuto a definire le specifiche, product documentation. Proprietà di un buon unit test:

- **Consistente e repeatable**: dà sempre lo stesso esito.
- **Fast**: veloce da eseguire.
- **Clean**: leggibile, con espressività chiara, semplice e densa.

> [!quote] Robert Martin, Clean Code
> What makes a clean test? Three things. Readability, readability, and readability.

## JUnit 5

> [!def] JUnit
> **Framework open-source per scrivere ed eseguire test in Java**, scritto originariamente da Erich Gamma e Kent Beck; fa parte della famiglia xUnit (nUnit, RUnit, PHPUnit, CppUnit…). È la libreria esterna più adottata nei progetti Java su GitHub.

L'architettura di JUnit 5 è a più livelli: `junit-jupiter-api` e `junit-jupiter-engine` girano sopra `junit-platform-engine` e `junit-platform-launcher`; il `junit-vintage-engine` supporta i vecchi test JUnit 4/3, ed è possibile integrare motori custom.

L'installazione è out-of-the-box in molti IDE (Eclipse, IntelliJ IDEA, NetBeans, VS Code), tramite build tools come Maven, Ant, Gradle, oppure scaricando manualmente gli artifact. L'annotazione `@Test` identifica i metodi di test.

```java
import org.junit.jupiter.api.Test;
class NotSoUsefulTest {
  @Test
  void alwaysPasses() { }
}
```

### Arrange, Act, Assert

La struttura di un test segue il pattern AAA:

```java
@Test
void test() {
  // Arrange
  ClassUnderTest cut = new ClassUnderTest();
  cut.initialize(list, of, parameters);
  // Act
  cut.performOperation();
  // Assert
  assertTrue(cut.someCondition());
  assertFalse(cut.someOtherCondition());
}
```

### Esecuzione dei test

- **IDE**: in Eclipse, right-click sulla test class, Run as → JUnit test.
- **Build tools**: con Maven, tramite il `maven-surefire-plugin`; utile in CI/CD.
- **ConsoleLauncher**: applicazione a riga di comando, scaricabile come jar eseguibile con tutte le dipendenze, eseguita con `java -jar junit-platform-console-standalone.jar --scan-classpath`.

### Lifecycle annotations

- **`@Test`**: marca i metodi di test.
- **`@BeforeAll`** / **`@AfterAll`**: metodi eseguiti una sola volta per l'intera test class, rispettivamente prima di tutti i test (e dei `@BeforeEach`) e dopo tutti i test (e i `@AfterEach`); su metodi statici, uno solo; utili per avviare/fermare server, aprire/chiudere connessioni.
- **`@BeforeEach`** / **`@AfterEach`**: metodi eseguiti prima/dopo di ogni singolo metodo di test.

L'ordine di esecuzione dei metodi non è garantito: ad esempio `test1WithFile` non è garantito che giri prima di `test2WithFile`.

> [!info] Test instance lifecycle
> Per default JUnit crea una **nuova istanza della test class prima di ogni test method**. Per eseguire tutti i test case sulla stessa istanza si annota la classe con `@TestInstance(Lifecycle.PER_CLASS)`.

### Assertions

> [!def] Assertions
> **Metodi utility usati per asserire dichiarativamente condizioni nei test**, definiti come metodi statici della classe `Assertions`; un'assertion fallita di solito lancia `AssertionFailedError`.

I metodi principali:

- **`assertTrue`/`assertFalse`**: accettano anche un messaggio custom o un message supplier.
- **`assertSame`/`assertNotSame`**: verificano l'identità del riferimento (`expected == actual`); per il valore tra due oggetti diversi si usa `assertEquals`.
- **`assertNull`/`assertNotNull`**: verificano che un riferimento sia (o non sia) null.
- **`assertArrayEquals`**: due array uguali (stessa lunghezza, verifica ricorsiva elemento per elemento).
- **`assertEquals` con delta**: per i floating point serve il parametro `delta`; è vero se `Math.abs(expected - actual) <= delta`.
- **`assertIterableEquals`**, **`assertTimeout`/`assertTimeoutPreemptively`**, **`assertThrows`/`assertDoesNotThrow`**: rispetto di iterable, vincoli di tempo (l'esecuzione deve stare in `Duration`), eccezioni attese/assenti.

```java
assertTimeoutPreemptively(Duration.ofMillis(300), () -> object.doStuff());
assertThrows(RuntimeException.class, () -> { throw new RuntimeException(); });
```

`assertAll` raccoglie più assertion in blocchi: la differenza con le assertion eseguite in sequenza è che **`assertAll` esegue sempre tutte le assertion**, anche se una fallisce.

```java
assertAll(
  () -> assertNotNull(grandPa.getName()),
  () -> assertTrue(grandPa.getAge() > 50),
  () -> assertEquals("M", grandPa.getSex())
);
```

### Test naming, nested e parametrized

**`@DisplayName`** dà nomi custom a classi e metodi di test: con spazi, caratteri speciali ed emoji. Con `@DisplayNameGeneration(DisplayNameGenerator.ReplaceUnderscores.class)` i underscore nei nomi dei metodi diventano spazi.

**`@Nested`** permette di creare test class inner che esprimono relazioni tra gruppi di test e organizzano il codice di test.

**Test parametrizzati**: permette di scrivere un solo test che gira più volte con input differenti. Un test parametrized è annotato con `@ParameterizedTest`, prende almeno un argomento ed è fornito di almeno un data source; JUnit esegue il metodo una volta per ogni input. JUnit valuta ogni data source separatamente, superando comunque i limiti di leggibilità dei loop (che fermano tutto alla prima assertion fallita o danno errori poco chiari).

I data sources principali:

- **`@EmptySource`**: un singolo argomento vuoto per un parametro di tipo `String`, collection o primitive array.
- **`@NullSource`**: un singolo argomento `null`; non si può usare con parametri primitivi.
- **`@ValueSource`**: un array di valori letterali, usati come argomenti del test.
- **`@MethodSource`**: un metodo che restituisce uno `Stream` da usare come input.

```java
@ParameterizedTest(name = "Test {index} ==> {0} + {1} is {2}")
@MethodSource("addInputProvider")
void shouldComputeTheSumCorrectly(int a, int b, int expected) {
  assertEquals(expected, Calculator.sum(a, b));
}
static Stream<Arguments> addInputProvider() {
  return Stream.of(Arguments.of(1, 9, 10), Arguments.of(0, 0, 0));
}
```

### Esecuzione condizionale e assumptions

**Disabilitare test**: se non si vuole eseguire un metodo di test lo si disabilita con `@Disabled` (incondizionato) o con annotazioni di condizione. I test disabilitati vengono saltati dal runner di JUnit. Annotazioni condizionali: `@DisabledOnOs`, `@EnableOnOs`, `@EnableForJreRange`, `@DisabledOnJre`.

**Assumptions**: metodi utility della classe `Assumptions` per eseguire condizionalmente test o parti di test; se un'assumption fallisce, il test (o la parte di test) viene saltato. `assumeTrue` interrompe l'intero test se la condizione non vale; `assumingThat` esegue condizionalmente solo un blocco.

### Extension model

Il comportamento di test class e test method si può estendere registrando **Extensions**, legate a specifiche fasi del ciclo di vita del test, che il JUnit engine chiama al raggiungimento della fase. Punti di estensione comuni:

- **Test instance post-processing** (es. inizializzare i parametri).
- **Parameter resolution** (es. aggiungere sorgenti di parametri).
- **Lifecycle callbacks** (es. eseguire un metodo custom dopo ogni test).

```java
@ExtendWith(DatabaseExtension.class)
class AnIntegrationTest {
  @InitDatabase  // custom annotation
  DatabaseDAO database;  // automatically initialized
}
```

## Assertion frameworks

> [!def] Assertion frameworks
> **Librerie che permettono di scrivere assertions migliori, e quindi test migliori, senza re-inventare la ruota**: più leggibili, più flessibili, con messaggi di errore più informativi. Esempi noti: Hamcrest, Google Truth, AssertJ.

I limiti delle assertion standard di JUnit emergono subito nella pratica. Con il metodo `getDivisors(int)` di `MathUtils`, la versione banale `assertEquals(expected, divisors)` è **brittle**: over-specifying, il test dipende dall'implementazione (ad esempio dall'ordine dei divisori), e può rompersi per una piccola modifica. La versione `assertTrue(divisors.containsAll(expected))` è **too loose** (under-specifying): passa anche con più elementi della lista. La combinazione `assertAll` di due `containsAll` risolve over/under specification, ma rende il test meno leggibile e i messaggi di errore restano poco informativi.

In generale con le assertion JUnit:

- I test possono diventare hard-to-read.
- C'è il rischio di over/under-specification: resistere alla tentazione di `assertEquals` quando non serve, e non accontentarsi di specifiche lasce.
- I messaggi di errore non sono sempre immediati.

## Hamcrest

> [!def] Hamcrest
> **Libreria di matchers che si combinano dichiarativamente per creare espressioni flessibili di intento**: i matcher object rappresentano condizioni e si combinano in assertion fluide, quasi linguaggio naturale. Non solo per il testing (validazione UI, filtering dei dati…).

Il punto d'ingresso è `assertThat(T actual, Matcher<? super T> matcher)`.

```java
// equivalenti
assertEquals(expected, actual);
assertThat(actual, equalTo(expected));
assertThat(actual, is(expected));
assertThat(actual, is(equalTo(expected)));
```

### Core, String, Comparable

- **`equalTo(o)`**: matcher per ogni oggetto uguale a `o` (secondo `o.equals()`).
- **`not(m)`**: complementa il matcher `m`.
- **`is(k)`**: dato un oggetto, `equalTo(k)`; dato un matcher, lo restituisce senza cambiarne il comportamento (solo leggibilità).
- **`containsString`**, **`startsWith`**, **`endsWith`** (e versioni `...IgnoringCase`): matcher su stringhe.
- **`greaterThan`**, **`greaterThanOrEqualTo`**, **`lessThan`**, **`lessThanOrEqualTo`**: matcher su Comparable; **`closeTo(c, delta)`** per valori numerici con errore ammissibile.

```java
assertThat("Hamcrest", is(not(equalTo("bar"))));
assertThat("Hamcrest", containsStringIgnoringCase("CRE"));
assertThat(10, is(lessThan(100)));
assertThat(a, is(closeTo(b, delta)));
```

### Logical matchers

- **`allOf(m1, …)`**: matcha solo se l'oggetto esaminato matcha tutti i matcher dati.
- **`anyOf(m1, …)`**: matcha solo se matcha almeno uno dei matcher dati.
- **`both(m1).and(m2)`** e **`either(m1).or(m2)`**: combinazioni binarie fluide.

```java
assertThat("Hamcrest", allOf(startsWith("Ham"), endsWith("crest")));
assertThat(123, anyOf(is(lessThan(50)), is(greaterThan(120))));
assertThat(123, either(is(lessThan(50))).or(is(greaterThan(130))));
```

### Object e Collection matchers

- **`hasProperty(s)`**: matcha gli oggetti che hanno la proprietà `s`; **`hasProperty(s, m)`**: quelli la cui proprietà `s` matcha `m`.
- **`hasItem(m)`**: matcha iterable che contengono un item che matcha `m`.
- **`contains(k1, …)`**: matcha solo se l'ennesimo elemento matcha l'ennesimo matcher (ordine richiesto).
- **`containsInAnyOrder(k1, …)`**: matcha se ogni elemento matcha esattamente un matcher, in qualunque ordine (stessa lunghezza).
- Sulle **Map**: **`hasKey(m)`**, **`hasValue(m)`**, **`hasEntry(m1, m2)`** (una chiave che matcha `m1` il cui valore matcha `m2`).

Il vantaggio pratico rispetto a JUnit: per verificare i divisori di 8 basta `assertThat(divisors, containsInAnyOrder(1, 2, 4, 8))`, con un messaggio tipo «expected: iterable with items [1, 2, 4, 8] in any order but: no item matches: <1> in [2, 4, 8]». Per verificare che in una lista ci sia almeno una `Car` con fuel `Electric` o `Hydrogen`:

```java
assertThat(Car.getCars(), hasItem(
  hasProperty("fuel", either(is("Electric")).or(is("Hydrogen")))
));
```

### Scrivere un matcher custom

Per creare un nuovo matcher si implementa l'interfaccia `Matcher<T>` (metodi `matches(Object actual)` e `describeMismatch(Object actual, Description mismatchDescription)`); in pratica conviene estendere una delle classi astratte `BaseMatcher<T>` o `TypeSafeMatcher<T>`. Nel metodo `matchesSafely` va la logica del match, in `describeTo` la descrizione da mostrare negli errori; un metodo statico factory esporta il matcher (es. `palindrome()`).

È possibile usare matcher Hamcrest anche come argument matchers di Mockito tramite la classe `MockitoHamcrest` (metodo `argThat`).

### AssertJ / Truth vs Hamcrest

**AssertJ** e **Google Truth** sono meno generali e basati sul method chaining:

- Vantaggi: niente «LISP-like parentheses hell», auto-completamento dell'IDE, messaggi di errore generalmente migliori.
- Vantaggi di Hamcrest: più generale, applicazioni fuori dal testing, utili per impostare expectation nel mocking.

```java
// AssertJ
assertThat(gamma.getName()).startsWith("Er").endsWith("ich");
// Truth
assertThat(theGangOfFour).containsExactly(gamma, helm, vliss, johnson).inOrder();
```

## Testing in isolamento

Una classe può dipendere da altre classi di aiuto (es. DAO, API). Testarla in isolamento richiede rimpiazzare le sue dipendenze con oggetti di test.

**Usare oggetti di produzione reali come helper nei unit test** ha svantaggi e può non essere possibile: quando un test fallisce non sappiamo se il bug è dentro l'unità o nelle sue dipendenze; un bug introdotto in un helper molto usato fa fallire una raffica di test in tutto il sistema; a volte non si può permettere di usare oggetti di produzione reali (es. `BankTransactionsDAO` o `MissileLauncher`).

> [!def] Test doubles
> **Sostituti di oggetti di produzione usati nei test**, classificati in:
> - **Fakes**: oggetti con implementazioni funzionanti ma non adatte alla produzione per limiti.
> - **Stubs**: rimpiazzano un componente reale e restituiscono risposte predefinite.
> - **Mocks**: stub configurabili e più avanzati, che registrano anche gli output indiretti dell'unità sotto test.

### Inversion of control

Se il manager istanzia internamente la sua dipendenza (`ExchangePlatform exchangeAPI = new ExchangePlatform()`), il design è cattivo: non si possono supportare più piattaforme di scambio e non c'è modo di usare un test double al posto dell'originale.

> [!def] Inversion of control
> **Le classi client devono poter fornire le dipendenze**: tramite costruttori, setter pubblici, builder, parametri di metodo. È fondamentale per rendere le unità testabili.

```java
class ExchangeStub implements ExchangeAPI {
  @Override
  public Asset exchange(String toSell, double amount, String toBuy) {
    return new Asset("BTC", 1.0);
  }
}
```

Scrivere stub e mock a mano può essere molto tedioso (molti metodi, molte condizioni per metodo: «quando amount < 1000 ritorna X, quando > 2000…») e potrebbe non essere riutilizzabile nel test successivo. Per questo esistono i **mocking framework**, che permettono di creare mock e stub facilmente; più popolari: Mockito, EasyMock, JMockit.

## Mockito

**Mockito** è il framework di mocking più noto in Java (top 10 delle librerie Java).

### Creazione e configurazione dei mock

I mock vengono creati con il metodo statico `T mock(Class classToMock)`; per default ogni metodo del mock ritorna il valore di default per il tipo di ritorno (`null` per gli oggetti, `false` per i boolean, `0` per i numeri).

```java
List mockedList = mock(ArrayList.class);
Map mockedMap = mock(Map.class);

when(mockedMap.get("Foo")).thenReturn("Bar");
doReturn("Bar").when(mockedList).get(2);  // forma alternativa
when(mockedList.size()).thenReturn(99);
```

Quando si invoca un metodo sul mock con una data lista di parametri, Mockito trova l'ultima regola di configurazione che «matcha» e la applica; se nessuna regola matcha, torna al default. **L'ordine di configurazione conta**, e le regole più generali vanno dichiarate prima delle più specifiche.

> [!def] Argument matchers
> **Matcher che specificano con meno precisione gli input di una configurazione o di una verifica su un mock**, per scrivere meno configurazione e test più flessibili. Ne esiste un ampio set built-in, combinabile alla maniera di Hamcrest: `any()`, `anyString()`, `anyCollection()`, `leq()`, `isNull()`, `lt()`…

```java
when(mockedList.get(anyInt())).thenReturn("Mockito!");  // generale
when(mockedList.get(lt(0))).thenThrow(IllegalArgumentException.class);
when(mockedList.get(-25)).thenReturn("MOCKITO!");       // specifico, dopo
```

### Answer personalizzate

Non si è limitati a valori di ritorno predefiniti: con l'interfaccia `Answer` si personalizza il comportamento del mock con un'azione calcolata al volo.

```java
when(myMock.get(anyInt())).thenAnswer(
  invocation -> ((Integer) invocation.getArgument(0)) + 1);
myMock.get(42);  // ritorna 43
```

### Verify

Nella fase assert dei test spesso ci si concentra sullo stato finale dell'unità sotto test (*testing by side-effects*), ma spesso non basta: serve anche verificare che sia stata fatta una chiamata corretta alla collaboratrice. Al di fuori del configurato, un mock di Mockito tiene traccia di **ogni chiamata ricevuta**: si può verificare il comportamento passato con il metodo `verify()` e le sue varianti.

```java
verify(myMock).size();                        // chiamata esattamente una volta
verify(myMock, times(3)).get(anyInt());       // tre volte con qualsiasi int
verify(myMock, atMost(3)).get(argThat(is(even())));
verify(myMock, atLeast(2)).get(0);
verifyNoInteractions(mockedStack);            // nessuna interazione
InOrder inOrder = inOrder(myMock);
inOrder.verify(myMock).get(19);
inOrder.verify(myMock).get(42);
inOrder.verify(myMock).get(99);
verifyNoMoreInteractions(myMock);
```

Se la verifica fallisce, il messaggio di errore punta al file e alla riga di dove è avvenuta l'interazione imprevista.

### Mockito e JUnit 5

Esiste l'estensione ufficiale **`mockito-junit-jupiter`** per JUnit 5: con `@ExtendWith(MockitoExtension.class)` si possono annotare i campi con `@Mock` (inizializzazione dei parametri) e ricevere mock come parametri dei metodi di test (parameter resolution).

```java
@ExtendWith(MockitoExtension.class)
class CryptocurrencyManagerTest {
  @Mock ExchangePlatformAPI api;
  // ...
}
```

> [!warning] Limiti di Mockito
> Con Mockito non è possibile mockare: i costruttori, i metodi statici, `equals()` e `hashCode()`. Se servono, o si rifattorizza, o si usano strumenti più «invasivi» come PowerMock (custom classloader e bytecode manipulation).

### Regole di mocking

1. **Mock behaviour, not data**: i POJO si istanziano direttamente, con builder se necessario.
2. **Do not mock types you don't own** (es. librerie third-party): potrebbe nascondere bug. Meglio interporre un adattatore (*adapter*) tra le unità e la libreria esterna e mockare l'adapter.