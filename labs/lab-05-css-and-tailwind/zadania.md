# Lab 5 (wprowadzenie): zadania z CSS i Tailwind CSS

Krótkie zadania utrwalające na plikach `index.html`, `style.css` oraz `tailwind.html` z folderu `css-intro`.
Nie wymagają Django — po każdej zmianie zapisz plik i odśwież go w przeglądarce.

---

### A1. Czysty CSS: personalizacja karty i podgląd w DevTools
W pliku `style.css` zmień wygląd karty z `index.html`:
1. zmień kolor przycisku `.btn` na zielony (`#059669`) oraz stan `.btn:hover` na ciemniejszy zielony (`#047857`),
2. zwiększ wewnętrzny odstęp karty (`.card`) z `20px` na `28px` i zaokrąglenie rogów na `16px`,
3. otwórz DevTools (`F12`), wskaż kartę i sprawdź na diagramie Box Model, że `padding` wynosi teraz `28`.

### A2. Czysty CSS: siatka dwóch kart (`display: grid`)
W `index.html` i `style.css` ułóż dwie karty specjalistów obok siebie:
1. w `index.html` zwiększ kontenerowi maksymalną szerokość (w `style.css`: `.container { max-width: 800px; }`) i owiń kartę w `<div class="cards-grid">...</div>`,
2. skopiuj cały blok `<article class="card">...</article>` poniżej pierwszego i zmień w nim dane (np. *mgr Jan Kowalski*, tryb *Stacjonarnie*, cena *200 zł*),
3. dodaj w `style.css` regułę `.cards-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 16px; }` i sprawdź efekt w przeglądarce.

### A3. Tailwind CSS: pasek nawigacji i tagi specjalizacji
Rozbuduj plik `tailwind.html`:
1. nad znacznikiem `<main>` dodaj prosty nagłówek `<header class="bg-white border-b border-slate-200">` z kontenerem `max-w-4xl mx-auto px-4 py-4 flex items-center justify-between` zawierającym nazwę *Konsultacje* po lewej i link *Specjaliści* po prawej,
2. wewnątrz karty (pod opisem `<p>`) dodaj wiersz tagów specjalizacji `<div class="mt-3 flex flex-wrap gap-1.5">` z 2–3 odznakami w stylu `<span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs text-slate-700">Terapia CBT</span>`.

### A4. Tailwind CSS: responsywna siatka kart (`md:grid-cols-2`)
W pliku `tailwind.html`:
1. zmień szerokość `<main>` z `max-w-md` na `max-w-4xl`,
2. owiń kartę w `<div class="grid gap-4 md:grid-cols-2">` i dodaj drugą kartę specjalisty (z innymi danymi),
3. sprawdź responsywność: powoli zwężaj okno przeglądarki (lub włącz widok telefonu w DevTools) — poniżej `768px` karty powinny ułożyć się jedna pod drugą, a na szerszym ekranie w dwóch kolumnach obok siebie.
