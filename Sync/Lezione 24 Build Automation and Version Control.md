# Lezione 24 Build Automation and Version Control

## Il processo software a cascata

Il **Waterfall model** organizza lo sviluppo in fasi sequenziali: Requirements Engineering, System Design, Software and UI Design, Implementation, Testing, Operation and Maintenance.

- **Requirements Engineering**: requisiti raccolti tramite interviste con gli stakeholder, personas, stories e scenarios; specificati con use case, linguaggio naturale e modelli di dominio.
- **System Design**: i requisiti sono allocati a sottosistemi software, i sottosistemi a risorse hardware; si usano pattern architetturali.
- **Software and UI Design**: si definiscono gli oggetti che realizzano ogni sottosistema, con design pattern, usability engineering e wireframing ad alta fedeltà.
- **Implementation**: ogni sottosistema è implementato con codice sorgente e altri artifact, clean code, framework e ORM, con focus sulla qualità del software.
- **Testing**: si assicura che il software soddisfi i clienti con code inspection, testing funzionale (unit, integration, system) e usability testing.
- **Operation and Maintenance**: il sistema è messo in uso pratico; la manutenzione serve a correggere errori non scoperti in fase di testing e ad adattare il software a cambiamenti dei requisiti o dell'ambiente.

## Build automation

Con la crescita di un progetto software, confezionare un pacchetto distribubile diventa complesso: controlli preliminari, download e aggiornamento delle dipendenze, compilazione, test, generazione della documentazione, code coverage e mutation testing.

Gestire questi passi manualmente o con script custom è una cattiva idea:

- **Reinventing the wheel**: si re-implementano soluzioni esistenti.
- **Maintenance overhead**: gli script vanno mantenuti a loro volta.
- **Limited scalability**: gli script non scalano con il progetto.
- **Lack of standardization**: nessuna convenzione condivisa.

Per questo si impiegano soluzioni dedicate di **build automation**, che gestiscono la maggior parte (o tutti) i passi della build/packaging; strumenti noti sono CMake, Ant, Gradle, Maven.

## Apache Maven

> [!def] Maven
> **Strumento di project management e comprehension** che fornisce meccanismi per gestire build, documentazione, reporting, dependencies, releases e distribution di un progetto.

### Build lifecycle

Maven è basato sul concetto di **build lifecycle**: processi per costruire e distribuire un particolare artifact. Tre lifecycle built-in:

- **default**: gestisce il deployment dell'intero progetto.
- **clean**: gestisce la pulizia del progetto (rimozione dei file temporanei).
- **site**: gestisce la creazione della documentazione del sito di progetto.

Un lifecycle è definito da una sequenza di **build phases**: una fase è responsabile di un passo specifico del ciclo di vita, ma ogni progetto la implementa a modo suo, legando **plugin goals** alla fase. Una fase consiste quindi di zero o più plugin goals.

Il lifecycle default include, tra le altre, le fasi: `validate`, `compile`, `test`, `package`, `verify`, `install`, `deploy`. Si possono eseguire solo alcune fasi: con `mvn package` girano solo validate, compile, test e package.

```bash
mvn help:describe -Dcmd=test
```

L'output mostra i plugin goals legati a ciascuna fase: nella fase `test` gira il `maven-surefire-plugin` goal `test`, nella fase `compile` il `maven-compiler-plugin` goal `compile`.

### Il Project Object Model (POM)

> [!def] POM
> **Unità fondamentale di lavoro in Maven**: un file XML che contiene le informazioni sul progetto e i dettagli di configurazione.

Un POM minimale specifica modelVersion, groupId, artifactId e version; il nome completo dell'artifact è la tripla `groupId:artifactId:version`.

```xml
<project>
  <modelVersion>4.0.0</modelVersion>
  <groupId>it.unina.swe</groupId>
  <artifactId>maven-example</artifactId>
  <version>1.0.0</version>
</project>
```

### Gestione delle dipendenze

Le dipendenze sono dichiarate nel `pom.xml` all'interno di `<dependencies>`, ognuna con coordinate `groupId`, `artifactId`, `version`.

```xml
<dependencies>
  <dependency>
    <groupId>com.google.guava</groupId>
    <artifactId>guava</artifactId>
    <version>33.5.0-jre</version>
  </dependency>
</dependencies>
```

### Plugin di ispezione del build plan

Il **Maven help plugin** dà informazioni su progetto e sistema; il goal `help:describe` elenca i goals legati a una fase. Alcuni plugin goals built-in sono già legati alle fasi: ad esempio i goals `compile` e `testCompile` del `maven-compiler-plugin` alle fasi `compile` e `test-compile` del lifecycle default. Con `help:effective-pom` si vede in dettaglio cosa Maven fa di default; in alternativa il **buildplan-maven-plugin** elenca tutte le esecuzioni di plugin di un progetto:

```bash
mvn fr.jcgay.maven.plugins:buildplan-maven-plugin:list
```

Il build plan per il packaging `jar` mostra plugin e fasi: `maven-clean-plugin`/`clean`, `maven-resources-plugin`/`process-resources` e `process-test-resources`, `maven-compiler-plugin`/`compile` e `test-compile`, `maven-surefire-plugin`/`test`, `maven-jar-plugin`/`package`, `maven-install-plugin`/`install`, `maven-deploy-plugin`/`deploy`.

Applicazioni tipiche: generazione di file JAR, generazione della documentazione con Maven e Javadoc, generazione delle specifiche OpenAPI per API REST JAX-RS.

## Version control con git

### Perché serve il version control

I software sono sviluppati in più di poche ore e coinvolgono più ingegneri, che nel tempo modificano gli stessi file. Nomi come `Main.java`, `Main_final.java`, `Main_final_2025_11_03_10_45.java`, `Main_final_final_v2_revised_final_I_promise.java` non vanno bene: non è facile tracciare chi ha cambiato cosa e perché, tornare a una versione precedente se qualcosa si rompe, gestire i conflitti.

> [!def] Version Control Systems (VCS)
> **Strumenti per registrare i cambiamenti a un insieme di file nel tempo**, così da poter riportare file o l'intero progetto a uno stato precedente e confrontare le modifiche nel tempo.

### Evoluzione dei VCS

- **Local version control**: copie dei file in directory (idealmente con timestamp, o con strumenti come RCS); error-prone e difficile collaborare con altre persone.
- **Centralized version control**: un server centrale contiene tutti i file, i client fanno *checkout*, modificano le copie locali e poi *check-inano* le modifiche al server; strumenti come Subversion e CVS. Il server è un **single point of failure**.
- **Distributed version control**: ogni repository locale è una copia completa di tutto ciò che sta sul server remoto; i client *clonano* e *pullano* dal remote, modificano le copie locali e poi *pushano* per sincronizzarsi con gli altri; strumenti come git e Mercurial.

### git

**git** è stato creato da Linus Torvalds nel 2005 ed è fast, fully distributed, non linear, molto popolare.

> [!info] git internals: object storage
> Lo storage di git è un **DAG di oggetti identificati dal loro hash SHA-1**:
> - **Blob**: l'oggetto più semplice, un insieme di byte corrispondenti a un file.
> - **Tree**: oggetto che rappresenta le directory.
> - **Commit**: riferisce un tree (lo stato dei file al momento del commit) e da 0 a n commit padre.

Le **references** (o heads o branches) sono puntatori a un nodo del DAG: a differenza dei nodi, immutabili, questi puntatori si possono spostare liberamente. La reference **HEAD** punta al branch attualmente attivo.

Nel DAG un esempio di evoluzione: nel primo commit esiste solo `test.txt`; nel secondo `new.txt` è aggiunto e `test.txt` aggiornato; nel terzo una directory `bak` contiene la copia originale di `test.txt`.

### Tracking changes

Il ciclo di vita dei file in git si ispeziona con `git status`, che distingue i file nelle tre aree: workspace, staging e repository locale (il comando `git add` passa dal workspace allo staging).

L'output di `git status` classifica i file:

- **Changes to be committed**: già in staging (si può annullare con `git restore --staged`).
- **Changes not staged for commit**: modificati ma non in staging (`git add` per includerli, `git restore` per scartare le modifiche).
- **Untracked files**: non tracciati (`git add` per includerli).

### Undoing changes

- `git commit --amend` è utile per rifare l'ultimo commit.
- `git checkout` sposta la label HEAD a un dato commit/branch, senza spostare i riferimenti dei branch.
- `git reset` sposta sia HEAD sia il ref del branch corrente.

### Remotes

I **remote repository** sono versioni del progetto ospitate da qualche parte e servono per collaborare con altri: collaborare significa pushare/pullare dati dai remoti per condividere il lavoro. Un progetto può avere numerosi remoti.

```bash
git remote -v
git remote add myremote https://github.com/coworker/repo
```

- `git push` carica i contenuti del repository locale su un remote.
- `git fetch` scarica dati dal remote indicato.
- `git pull` scarica dati dal remote e aggiorna subito il repository locale per allinearlo a quel contenuto.

### Conflitti e branching

Quando più sviluppatori modificano lo stesso contenuto, git non sempre riesce a fare il merge automaticamente: in alcuni casi i conflitti vanno risolti manualmente.

Nel branching collaborativo, alcuni sviluppatori correggono bug, altri aggiungono feature: se tutti lavorassero sul branch *main* i conflitti sarebbero frequenti, e in alcuni contesti (es. CI/CD) il *main* deve restare sempre buildable.

> [!def] Branch
> **Puntatore a un commit** che permette agli sviluppatori di isolare il proprio lavoro.

```bash
git branch          # elenca i branch
git branch feature  # crea un nuovo branch
git checkout feature # o git switch feature: sposta HEAD
```

### Integrare storie forkate: merge e rebase

> [!def] git merge
> **Comando che ricompone storie forkate**: viene creato un nuovo *merge commit*, che ha come padri i commit referenziati dai branch uniti; possono sorgere conflitti.

> [!def] git rebase
> **Risolve lo stesso problema di merge** copiando il branch target «sopra» quello corrente: non crea un merge commit, quindi la storia risulta più pulita.