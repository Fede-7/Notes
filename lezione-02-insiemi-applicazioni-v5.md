# Lezione 02 Geometria 26-27: nozioni algebriche

## Insiemi e notazioni

> [!tip] Prima di leggere
> Quali sono gli insiemi di numeri "primitivi" del corso?
> Che differenza c'è tra ∈, ⊆ e l'appartenenza di un insieme alle sue parti?

> [!def] I numeri del corso
> `N = {1, 2, 3, ...} = {x | x è numero naturale}`; `Z = {..., -2, -1, 0, 1, 2, ...} = {y | y è numero relativo}`; `Q = {m/n | m ∈ Z, n ∈ N}`; `R = {m.c1c2... | m ∈ Z, c_i ∈ {0..9}}`; `C = {α + βi | α, β ∈ R}`.

Gli **insiemi** sono l'oggetto primitivo del corso. La notazione di appartenenza: `a ∈ A` significa che `a` è elemento di `A`; con `A = {1, 3, 5}` si ha `5 ∈ A`, `2 ∉ A`, ma `{5} ⊆ A` (un insieme può essere sottoinsieme di un altro). L'**insieme delle parti** di `A` è `P(A) = {∅, {1}, {3}, {5}, {1,3}, {1,5}, {3,5}, A}`, e `{5} ∈ P(A)`.

L'inclusione si definisce così: `A ⊆ B` vale se ogni elemento di `A` è anche elemento di `B`; `A = B` se `A ⊆ B` e `B ⊆ A`; `A ⊂ B` se `A ⊆ B` e `A ≠ B`.

> [!warning] Non tutte le proprietà vanno bene
> L'insieme `S = {X | X ∉ X}` degli insiemi che non contengono sé stessi porta al **paradosso**[^1]: se `S ∈ S` allora `S ∉ S`.

> [!esercizio] Domanda 1
> Come si definisce Q e C in termini di N, Z e R?

> [!esercizio] Domanda 2
> Qual è la differenza tra 5 ∈ A e {5} ⊆ A quando A = {1, 3, 5}?

> [!esercizio] Domanda 3
> Perché S = {X | X ∉ X} è un paradosso?

## Operazioni fra insiemi

> [!tip] Prima di leggere
> Con quali quattro operazioni si combinano gli insiemi e che cosa resta della legge di De Morgan?

Le operazioni fra insiemi sono quattro:

- **Unione**: `A ∪ B = {x | x ∈ A oppure x ∈ B}`.
- **Intersezione**: `A ∩ B = {x | x ∈ A e x ∈ B}`.
- **Differenza**: `A − B = {x | x ∈ A e x ∉ B}`.
- **Complementare**: con `B ⊆ X`, `X − B = C_X(B)`.

> [!teorema] Legge di De Morgan
> `C_X(A) ∩ C_X(B) = C_X(A ∪ B)`; il docente precisa che questa legge non la dimostra.

> [!esercizio] Domanda 4
> Con quale formula si scrive la differenza A − B?

> [!esercizio] Domanda 5
> Che cosa afferma la legge di De Morgan sugli insiemi?

[^1]: Paradosso: affermazione che si contraddice sia supponendola vera sia supponendola falsa; qui, la domanda «S ∈ S?» per S = {X | X ∉ X}.

## Coppie e prodotto cartesiano

> [!tip] Prima di leggere
> Perché (3,5) e (5,3) non sono la stessa cosa, e che cosa contiene A × B?

> [!2colum] Insieme vs coppia
> Un **insieme** non tiene conto dell'ordine: `{3,5} = {5,3}`. Un'altra notazione per le coppie è `{3,3,5,5} = {3,5,5,3}` e `{3,{3,3}}`.
>
> ---
>
> Una **coppia** invece sì: `(3,5) ≠ (5,3)`; `(3,3)` è la coppia con elementi uguali.

> [!def] Prodotto cartesiano
> Con A, B non vuoti: `A × B = {(a,b) | a ∈ A, b ∈ B}`[^2].

> [!example] Il prodotto dell'esempio
> Con `A = {□, ★, π}` e `B = {3, π}` si ha `A × B = {(□,3), (□,π), (★,3), (★,π), (π,3), (π,π)}`.

> [!esercizio] Domanda 6
> Che differenza c'è fra {3,5} e (3,5)?

> [!esercizio] Domanda 7
> Come si definisce il prodotto cartesiano A × B?

## Relazioni

> [!tip] Prima di leggere
> Che cos'è una relazione fra due insiemi e come si scrive la sua inversa?

> [!def] Relazione
> Una relazione tra A e B è un sottoinsieme `R ⊆ A × B`. Se `(a,b) ∈ R` si dice che `a` è in relazione con `b` e si scrive `a R b`.

> [!example] La relazione dell'esempio
> Con `R = {(□,3), (□,π), (★,π)}` si ha `□ R 3`, `□ R π`, `★ R π` e `R ⊆ A × B`.

> [!def] Relazione inversa
> `R⁻¹ = {(b,a) | (a,b) ∈ R} ⊆ B × A`. Esempio: da `3 R⁻¹ ` si ha `R⁻¹ = {(3,□), (π,□), (π,★)}`.

> [!esercizio] Domanda 8
> Che cos'è una relazione fra A e B?

> [!esercizio] Domanda 9
> Come si costruisce la relazione inversa R⁻¹?

[^2]: Prodotto cartesiano: insieme di tutte le coppie ordinate (a,b) con primo elemento in A e secondo in B.

## Applicazioni

> [!tip] Prima di leggere
> Che differenza c'è fra una relazione qualsiasi e un'applicazione, e come si indica l'immagine di un sottoinsieme?

> [!def] Applicazione
> Un'applicazione da A in B è una relazione `ρ ⊆ A × B` tale che `∀a ∈ A, ∃! b ∈ B: (a,b) ∈ ρ`. La relazione d'esempio della sezione precedente NON è un'applicazione: `□` ha due immagini (3 e π), quindi manca l'unicità.

Notazioni: `a | b` indica anche `ρ(a) = b`; si scrive `ρ: A → B` con **dominio** A e **codominio** B. Per `X ⊆ A`: `ρ(X) = {b ∈ B | ∃a ∈ X: ρ(a) = b} = {ρ(a) | a ∈ X}`.

> [!esercizio] Domanda 10
> Quale condizione distingue un'applicazione da una relazione qualsiasi?

> [!esercizio] Domanda 11
> Come si indica l'immagine di un sottoinsieme X ⊆ A mediante ρ?

## Immagine e controimmagine

> [!tip] Prima di leggere
> Che differenza c'è fra immagine di A e controimmagine di Y, e perché la controimmagine NON è la relazione inversa?

> [!def] Immagine
> `ρ(A) = {ρ(a) | a ∈ A} =: Im ρ ⊆ B`; per `a ∈ A`, `{ρ(a)} = ρ(a)`.

> [!def] Controimmagine
> Per `Y ⊆ B`: `ρ⁻¹(Y) = {x ∈ A | ρ(x) ∈ Y}`. Attenzione: NON è la relazione inversa, che sta in `B × A`.

> [!example] I controimmagini dell'esempio
> `ρ⁻¹({3}) = {★, π}`; e con `A = {□, ★, π}`, `B = N`, `Y = {3,5,7}`, `ρ = {(□,6), (★,8), (π,10)}` si ha `ρ⁻¹(Y) = ∅`.

> [!esercizio] Domanda 12
> La controimmagine ρ⁻¹(Y) coincide con la relazione inversa di ρ?

> [!esercizio] Domanda 13
> Con ρ = {(□,6), (★,8), (π,10)} e Y = {3,5,7}, quanto vale ρ⁻¹(Y)?

## Iniettiva, suriettiva, biettiva

> [!tip] Prima di leggere
> Quando un'applicazione è iniettiva, suriettiva, biettiva?

> [!def] Iniettiva
> `ρ: A → B` è iniettiva se elementi distinti di A hanno immagini distinte: `∀x,y ∈ A, x ≠ y ⇒ ρ(x) ≠ ρ(y)`, equivalentemente `ρ(x) = ρ(y) ⇒ x = y`.

> [!def] Suriettiva
> `ρ` è suriettiva se ogni elemento di B è immagine di qualche elemento di A: `∀b ∈ B, ∃a ∈ A: ρ(a) = b`.

> [!def] Biettiva
> `ρ` è biettiva se è iniettiva e suriettiva, ossia `∀b ∈ B, ∃! a ∈ A: ρ(a) = b`[^3].

> [!esercizio] Domanda 14
> Qual è la definizione equivalente di iniettività tramite l'implicazione inversa?

> [!esercizio] Domanda 15
> Che cosa richiede la suriettività?

> [!esercizio] Domanda 16
> Come si caratterizza una biettione in una sola formula?

## Restrizione

> [!tip] Prima di leggere
> Come si restringe un'applicazione a un sottoinsieme del dominio e del codominio?

> [!def] Restrizione
> Per `ρ: A → B` e `X ⊆ A`: `ρ|_X: X → B`, `x ↦ ρ(x)`; come insieme di coppie `ρ|_X = ρ ∩ (X × B)`.

> [!example] La restrizione dell'esempio
> Con `X = {□, π}` si ha `ρ|_X: □ ↦ 6, π ↦ 10`, cioè `ρ|_X = {(□,6), (π,10)} = ρ ∩ (X × B)` (manca `(★,8)`).

Restringere il **codominio**: si può fare solo se `Im ρ ⊆ Y`; esempio: `Im ρ = {6,8,10} ⊆ Y = {6,8,10,...}`.

> [!esercizio] Domanda 17
> Come si scrive la restrizione di ρ a X come insieme di coppie?

> [!esercizio] Domanda 18
> Quando si può restringere il codominio a Y?

[^3]: Biettiva: applicazione insieme iniettiva e suriettiva; ogni elemento del codominio ha esattamente una preimmagine.

## Relazione inversa di un'applicazione

> [!tip] Prima di leggere
> La inversa di un'applicazione è sempre un'applicazione? Quando lo è?

Dato `ρ: A → B`, la relazione inversa è `ρ⁻¹ = {(b,a) | ρ(a) = b} ⊆ B × A`.

> [!example] La inversa di x ↦ x²
> `A = Z`, `B = N`, `ρ: Z → N`, `x ↦ x²`; allora `ρ = {(a,a²) | a ∈ Z}` e `ρ⁻¹ = {(a²,a) | a ∈ Z}`.

> [!warning] In generale ρ⁻¹ non è un'applicazione
> Esempio: `A = {□,★,π}`, `B = N`, `ρ: □ ↦ 1, ★ ↦ 2, π ↦ 3` è iniettiva, ma `ρ⁻¹` non è un'applicazione: per `4 ∈ B` non esiste `a` con `(4,a) ∈ ρ⁻¹`.

Regola del docente: `ρ⁻¹` è applicazione **se e solo se** `ρ` è biettiva. OSSERVAZIONE: se `ρ⁻¹` è applicazione, allora `ρ⁻¹` è biettiva se e solo se `ρ` è applicazione.

> [!esercizio] Domanda 19
> Perché ρ⁻¹ con ρ: □ ↦ 1, ★ ↦ 2, π ↦ 3 non è un'applicazione?

> [!esercizio] Domanda 20
> Quando la relazione inversa di ρ è a sua volta un'applicazione?

> [!esercizio] Domanda 21
> Che cosa dice l'osservazione sulla biettività di ρ⁻¹?

## Composizione

> [!tip] Prima di leggere
> Come si compone due applicazioni e l'operazione è commutativa?

> [!def] Applicazione composta
> Con `A, B, C` non vuoti, `ρ: A → B` e `g: B → C`: `g ∘ ρ: A → C`, `a ↦ ρ(a) ↦ g(ρ(a))`.

> [!example] La composta dell'esempio
> `A = {1,2,3}`, `B = {x,y,z,0}`, `C = {0,1}`; `ρ: 1↦x, 2↦z, 3↦x`; `g: x↦0, y↦1, z↦1, 0↦0`; allora `g∘ρ: A→C` con `g∘ρ(1)=0`, `g∘ρ(2)=1`, `g∘ρ(3)=0`.

La composizione è **associativa** ma NON è commutativa: in generale `ρ∘g ≠ g∘ρ`.

> [!esercizio] Domanda 22
> Come si calcola g∘ρ(a)?

> [!esercizio] Domanda 23
> La composizione di applicazioni è commutativa?

## Risposte alle domande

Prova a rispondere a ogni domanda prima di leggere la risposta.

- **Domanda 1**: Q è l'insieme dei rapporti m/n con m ∈ Z e n ∈ N; C è l'insieme dei numeri α + βi con α, β ∈ R.
- **Domanda 2**: 5 è un elemento di A, mentre {5} è un insieme contenuto in A: l'appartenenza e l'inclusione sono due relazioni diverse.
- **Domanda 3**: Perché se S appartenesse a sé stesso dovrebbe non contenerlo, e viceversa: la domanda "S ∈ S?" si contraddice in entrambi i casi.
- **Domanda 4**: A − B = {x | x ∈ A e x ∉ B}: gli elementi che stanno in A ma non in B.
- **Domanda 5**: Che l'intersezione dei complementari di A e B è il complementare della loro unione: C_X(A) ∩ C_X(B) = C_X(A ∪ B).
- **Domanda 6**: {3,5} è un insieme, dove l'ordine non conta e vale {3,5} = {5,3}; (3,5) è una coppia ordinata, dove (3,5) ≠ (5,3).
- **Domanda 7**: Come l'insieme di tutte le coppie (a,b) con a ∈ A e b ∈ B.
- **Domanda 8**: Un sottoinsieme del prodotto cartesiano A × B; le sue coppie sono le coppie in relazione.
- **Domanda 9**: Scambiando gli elementi di ogni coppia di R: R⁻¹ = {(b,a) | (a,b) ∈ R}, che sta in B × A.
- **Domanda 10**: Che per ogni elemento del dominio esista esattamente un elemento del codominio associato: ∀a ∈ A, ∃! b ∈ B con (a,b) ∈ ρ.
- **Domanda 11**: ρ(X) = {b ∈ B | ∃a ∈ X: ρ(a) = b} = {ρ(a) | a ∈ X}.
- **Domanda 12**: No: ρ⁻¹(Y) è un sottoinsieme di A (gli elementi il cui immagine sta in Y), mentre la relazione inversa è un sottoinsieme di B × A.
- **Domanda 13**: ∅, perché nessuna delle immagini 6, 8, 10 appartiene a Y.
- **Domanda 14**: ρ(x) = ρ(y) ⇒ x = y: se due elementi hanno la stessa immagine allora sono uguali.
- **Domanda 15**: Che ogni elemento del codominio B sia immagine di almeno un elemento di A: ∀b ∈ B, ∃a ∈ A con ρ(a) = b.
- **Domanda 16**: ∀b ∈ B, ∃! a ∈ A: ρ(a) = b: ogni b ha esattamente una preimmagine.
- **Domanda 17**: ρ|_X = ρ ∩ (X × B): si tengono solo le coppie il cui primo elemento sta in X.
- **Domanda 18**: Solo se Im ρ ⊆ Y: l'immagine deve stare dentro il nuovo codominio.
- **Domanda 19**: Perché 4 ∈ B non ha preimmagine: non esiste a con (4,a) ∈ ρ⁻¹, quindi manca l'esistenza richiesta dalla definizione di applicazione.
- **Domanda 20**: Se e solo se ρ è biettiva (iniettiva + suriettiva): ogni b ha esattamente una preimmagine.
- **Domanda 21**: Se ρ⁻¹ è applicazione, allora ρ⁻¹ è biettiva se e solo se ρ è applicazione.
- **Domanda 22**: Si applica prima ρ e poi g: a ↦ ρ(a) ↦ g(ρ(a)).
- **Domanda 23**: No: in generale g∘ρ ≠ ρ∘g; è però associativa.
