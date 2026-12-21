# Lezione 01 — «Prologo»: Nozioni Algebriche

*Digitalizzazione fedele di `Test_appunti_handwrite.pdf` (Geometria 26-27 Annunziata, pagine 1-4).*

## Insieme

Oggetto primitivo.

- `N = {1, 2, 3, ...} = {x | x è numero naturale}`
- `Z = {0, ±1, ±2, ...} = {y | y è numero relativo}`
- `Q = {m/n | m ∈ Z, n ∈ N}`
- `R = {m.c1c2... | m ∈ Z, c_i ∈ {0..9} ∀i}`
- `C = {α + βi | α, β ∈ R}`

## Proprietà e dimostrazioni

P, Q dato x, P(x), Q(x).

`P(x) ⇒ Q(x)` che è equivalente a `Q(x) ⇒ P(x)`.

> [!example] Un po' di notazioni
> `A`, `a ∈ A`.
> `A = {1, 3, 5}`: `5 ∈ A`, `2 ∉ A`, `{5} ⊆ A`.
> Insieme delle parti: `P(A) = {∅, {1}, {3}, {5}, {1,3}, {1,5}, {3,5}, A}`.[^1]
> `{5} ∈ P(A)`.

> [!aside] Nota a margine
> `2 ∉ A` si legge «2 NON è appartenente».

`S = {X | X ∉ X}` — *insiemi* — «sembrerebbe ok, per esempio A rispetta questa proprietà».

Se `S ∈ S` allora `S ∉ S`. **PARADOSSO**.

> [!aside] Nota a margine
> Non tutte le proprietà vanno bene!

## Contenuto

A, B insiemi.

- `A ⊆ B` (def) ogni elemento di A è anche elemento di B
- `A = B` (def) `A ⊆ B` e `B ⊆ A`
- `A  B` (def) `A ⊆ B` e `A ≠ B` ⇔ `A ⊆ B` e `B ⊄ A`

> [!aside] Nota a margine
> Notazione equivalente: `A ⊂ B`.

## Operazioni fra insiemi

- `A ∪ B = {x | x ∈ A oppure x ∈ B}` — **Unione**. *Diagramma di Venn molto utili: due cerchi A, B che si intersecano, zona complessiva ombreggiata.*
- `A ∩ B = {x | x ∈ A e x ∈ B}` — **Intersezione**. *Diagramma di Venn: solo la zona comune ombreggiata.*
- `A − B = {x | x ∈ A e x ∉ B}` — **Differenza**. *Diagramma di Venn: zona di A fuori da B ombreggiata.*
- `B ⊆ X`, `X − B =: C_X(B)` — **Complementare**.

```tikz
\begin{tikzpicture}[scale=1.1,font=\small]
% --- Unione ---
\begin{scope}
\fill[gray!20] (0,0) circle (1); \fill[gray!20] (1.4,0) circle (1);
\draw[thick] (0,0) circle (1); \draw[thick] (1.4,0) circle (1);
\node[above=2pt] at (0,1) {$A$}; \node[above=2pt] at (1.4,1) {$B$};
\node[right=2.9cm] at (0.7,0) {$A\cup B$};
\end{scope}
% --- Intersezione ---
\begin{scope}[yshift=-3cm]
\begin{scope}\clip (0,0) circle (1); \fill[pattern=north east lines,gray] (1.4,0) circle (1);\end{scope}
\draw[thick] (0,0) circle (1); \draw[thick] (1.4,0) circle (1);
\node[above=2pt] at (0,1) {$A$}; \node[above=2pt] at (1.4,1) {$B$};
\node[right=2.9cm] at (0.7,0) {$A\cap B$};
\end{scope}
% --- Differenza ---
\begin{scope}[yshift=-6cm]
\fill[pattern=crosshatch dots,gray] (0,0) circle (1);
\fill[white] (1.4,0) circle (1);
\draw[thick] (0,0) circle (1); \draw[thick,dashed] (1.4,0) circle (1);
\node[above=2pt] at (0,1) {$A$}; \node[above=2pt] at (1.4,1) {$B$};
\node[right=2.9cm] at (0.7,0) {$A\setminus B$};
\end{scope}
\end{tikzpicture}
```
*Diagrammi di Venn: unione, intersezione (tratteggiata), differenza (A meno B, B tratteggiata).*

`C_X(A) ∩ C_X(B) = C_X(A ∪ B)` — Legge di De Morgan che non dimostriamo.

## Esempio: insieme vs coppia

> [!example]
> `{3,5} = {5,3}`, `{3,5} = {5,3}` — insieme.
> `(3,5) ≠ (5,3)` — coppia.
> `(3,3)`.
> Altra notazione per indicare coppie: `{3,{3,5,5}} = {3,5,5,3}`, `{3,{3,3,3}}`.

## Prodotto cartesiano

A, B non vuoti:

`A × B = {(a,b) | a ∈ A, b ∈ B}`

> [!example]
> `A = {□, ★, π}`, `B = {3, π}`.
> `A × B = {(□,3), (□,π), (★,3), (★,π), (π,3), (π,π)}`.
> E per esempio `(7,π) ∉ A × B`.

## Relazioni

Una **relazione** tra A e B è un sottoinsieme `R ⊆ A × B`. Se `(a,b) ∈ R` allora diciamo che `a` è in relazione con `b` e scriviamo `a R b`.

> [!example]
> `R = {(□,3), (□,π), (★,π)}`: `□ R 3`, `□ R π`, `★ R π`.
> `R ⊆ A × B`.

Se A, B insiemi non vuoti e `R ⊆ A × B` allora `R⁻¹ = {(b,a) | (a,b) ∈ R} ⊆ B × A` si dice **relazione inversa** di R.

> [!example]
> `3 R⁻¹ `: `R⁻¹ = {(3,□), (π,□), (π,★)}`.

## Applicazione

A, B non vuoti. Un'**applicazione** da A in B è relazione tra A e B, `f ⊆ A × B`, tale che:

`∀a ∈ A, ∃! b ∈ B : (a,b) ∈ f`

> [!example]
> R di prima non lo è.
> `f = {(□,π), (★,3), (π,3)}`.

Notazioni: `a | b` anche `f(a) = b`; `f: A → B` con **dominio** A e **codominio** B.

`X ⊆ A`: `f(X) = {b ∈ B | ∃a ∈ X: f(a) = b} = {f(a) | a ∈ X}`.

> [!example]
> *Diagramma: due ovali A e B con frecce di f da elementi di A a elementi di B; a destra A = {□, π, ...}, B = {3, 7} con frecce.*

## Immagine e controimmagine

`f(A) = {f(a) | a ∈ A} =: Im f ⊆ B` — **Immagine di f**.

`a ∈ A`, `f({a}) = {f(a)}`.

> [!aside] Nota a margine
> NON è la relazione inversa.

`Y ⊆ B`: `f⁻¹(Y) = {x ∈ A | f(x) ∈ Y}` — **Controimmagine** oppure **Immagine inversa di Y mediante f**.

> [!example]
> `f⁻¹({3}) = {★, π}`.

> [!example]
> `A = {□, ★, π}`, `B = N`, `Y = {3,5,7} ⊆ B`.
> `f = {(□,6), (★,8), (π,10)}`.
> `f⁻¹(Y) = ∅`.

## Applicazioni: iniettiva, suriettiva, biettiva

`f: A → B`.

f è **iniettiva** se elementi distinti di A fa corrispondere elementi distinti di B, ossia

`∀x,y ∈ A, x ≠ y ⇒ f(x) ≠ f(y)`

o equivalentemente, `f(x) = f(y) ⇒ x = y`.

f è **suriettiva** se ogni elemento di B è immagine di un elemento di A, ossia

`∀b ∈ B, ∃a ∈ A : f(a) = b`

f è **biettiva** se è iniettiva e suriettiva, ossia

`∀b ∈ B, ∃! a ∈ A : f(a) = b`

## Restrizione

`f: A → B`, `f ⊆ A × B`. `X ⊆ A`: `f|_X : X → B`, `x ↦ f(x)` — Restrizione di f ad X.

`f|_X = f ∩ (X × B)`

> [!example]
> `X = {□, π}`: `f|_X : X → B`, `□ ↦ 6`, `π ↦ 10`.
> `f|_X = {(□,6), (π,10)} = f ∩ (X × B)` — *non c'è (★,8)*.

**Restringere il codominio**: Devo avere `Im f ⊆ Y`.

> [!example]
> `Im f = {6,8,10} ⊆ Y = {6,8,10,...}`.

## Relazione inversa di un'applicazione

`f: A → B`, posso considerare la relazione inversa di f:

`f⁻¹ = {(b,a) | f(a) = b} ⊆ B × A`

> [!example]
> `A = Z`, `B = N`, `f: Z → N`, `x ↦ x²`.
> `f = {(a,a²) | a ∈ Z}`, `f⁻¹ = {(a²,a) | a ∈ Z} = {(b,a) | a² = b}`.

In generale `f⁻¹` **non è un'applicazione**.

> [!example] Esempio mio
> `A = {□, ★, π}`, `B = N`.
> `f: □ ↦ 1`, `★ ↦ 2`, `π ↦ 3` — f è applicazione iniettiva.
> `f⁻¹` non è applicazione: `4 ∈ B`, `∄a ∈ A: (4,a) ∈ f⁻¹`, quindi non rispetta la proprietà di applicazione.

`f⁻¹` è applicazione ⇔ f è biettiva.

**OSSERVAZIONE**: Se `f⁻¹` è applicazione, allora `f⁻¹` è biettiva ⇔ f è applicazione.

## Composizione

A, B, C insiemi non vuoti. `f: A → B`, `g: B → C`. L'applicazione **composta** è

`g ∘ f : A → B → C`, `a ↦ f(a) ↦ g(f(a))`

> [!example]
> `A = {1,2,3}`, `B = {x,y,z,0}`, `C = {0,1}`.
> `f: 1 ↦ x`, `2 ↦ z`, `3 ↦ x`. `g: x ↦ 0`, `y ↦ 1`, `z ↦ 1`, `0 ↦ 0`.
> `g ∘ f : A → C` con `1 ↦ x ↦ 0`, `2 ↦ z ↦ 1`, `3 ↦ x ↦ 0`.
> `g∘f(1) = 0`, `g∘f(2) = 1`, `g∘f(3) = 0`.

Questa operazione tra funzioni è **associativa**, **NON è commutativa**: `f ∘ g ≠ g ∘ f`.
[^1]: Insieme delle parti (conjunctive set): l’insieme di tutti i sottoinsiemi di A.
