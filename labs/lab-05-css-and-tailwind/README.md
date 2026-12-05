# Lab 5 (wprowadzenie): Podstawy CSS i Tailwind CSS

**Cel:** krótkie, praktyczne wprowadzenie do stylizacji stron WWW w czystym **CSS**, a następnie przejście do biblioteki **Tailwind CSS**
używanej w [labie 5](../lab-05/README.md). Po przerobieniu tego materiału będziesz rozumieć, skąd biorą się klasy Tailwinda
i jak czytać oraz modyfikować szablony HTML w Django.

| Część | Czas | Temat |
|---|---|---|
| 1 | ~20 min | Podstawy CSS: selektory, Box Model, Flexbox, Grid, `:hover` i DevTools |
| 2 | ~20 min | Tailwind CSS: *utility-first*, CDN, logika nazw klas i przepisanie przykładu 1:1 |

**Wymagania:** wyłącznie **VS Code** i **przeglądarka internetowa** (nie potrzebujesz Django ani Node.js).

> 📌 **Zanim zaczniesz:** utwórz na pulpicie lub w folderze roboczym nowy pusty folder **`css-intro`** i otwórz go w VS Code.
> Pliki HTML z tego wprowadzenia otwierasz bezpośrednio w przeglądarce (dwuklik na pliku albo przeciągnięcie na okno przeglądarki).

---

## Część 1: Krótkie wprowadzenie do CSS

### 1.1. HTML to struktura, CSS to wygląd

- **HTML** opisuje *co* jest na stronie (nagłówek `<h1>`, akapit `<p>`, link `<a>`, przycisk `<button>`, karta `<article>`).
- **CSS** (*Cascading Style Sheets*) opisuje *jak to wygląda* (kolory, czcionki, odstępy, ramki, układ kolumn).

CSS można dodać do strony na 3 sposoby:

1. **Liniowo** w atrybucie `style="..."` na konkretnym elemencie (dobre tylko do szybkich testów):
   ```html
   <p style="color: #4f46e5;">Tekst w kolorze indygo</p>
   ```
2. **Wewnętrznie** w znaczniku `<style>` w `<head>` pliku HTML.
3. **Zewnętrzny plik `.css`** podłączony w `<head>` — **standard w projektach**:
   ```html
   <link rel="stylesheet" href="style.css">
   ```

### 1.2. Anatomia reguły i podstawowe selektory

Każda reguła CSS składa się z **selektora** (co stylujemy) oraz listy par **`właściwość: wartość;`** (jak to wygląda):

```css
.card {
  background-color: white;
  border-radius: 12px;
  padding: 20px;
}
```

Trzy selektory, które wystarczą na 95% codziennej pracy:

| Selektor | Przykład | Co wybiera? |
|---|---|---|
| **Element (tag)** | `p { ... }` | wszystkie akapity `<p>` na stronie |
| **Klasa (`.`)** | `.card { ... }` | wszystkie elementy z `class="card"` (można używać wielokrotnie — najczęstszy wybór!) |
| **Identyfikator (`#`)** | `#header { ... }` | jeden unikalny element z `id="header"` |

Możesz też stylować **stany** elementów (pseudoklasy), np. najechanie kursorem:

```css
.btn:hover {
  background-color: #4338ca;
}
```

> 💡 **Kaskada (dlaczego „Cascading”?)**: jeśli dwie reguły dotyczą tego samego elementu, wygrywa bardziej szczegółowa
> (`#id` > `.klasa` > `tag`), a przy równej szczegółowości — ta zapisana **niżej** w pliku CSS.

### 1.3. Box Model — najważniejsza koncepcja w CSS

Każdy element HTML przeglądarka traktuje jak **prostokątne pudełko** złożone z 4 warstw:

```text
+---------------------------------------------+
|  margin  (odstęp ZEWNĘTRZNY od sąsiadów)    |
|  +---------------------------------------+  |
|  |  border  (ramka wokół elementu)       |  |
|  |  +---------------------------------+  |  |
|  |  |  padding  (odstęp WEWNĘTRZNY)   |  |  |
|  |  |  +---------------------------+  |  |  |
|  |  |  |   content (tekst/obraz)   |  |  |  |
|  |  |  +---------------------------+  |  |  |
|  |  +---------------------------------+  |  |
|  +---------------------------------------+  |
+---------------------------------------------+
```

Najczęstsze pomyłki początkujących znikają, gdy zapamiętasz jedną zasadę:
- **`padding`** odsuwa treść **od wewnątrz** od ramki (powiększa tło elementu, np. wnętrze przycisku lub karty),
- **`margin`** odsuwa cały element **od zewnątrz** od innych elementów (np. odstęp pod nagłówkiem).

### 1.4. Układ elementów: Flexbox i Grid w 2 minuty

Domyślnie elementy blokowe (`<div>`, `<p>`, `<article>`) układają się jeden pod drugim. Aby ułożyć je obok siebie, używamy dwóch narzędzi:

1. **Flexbox** (`display: flex`) — układ w **jednej osi** (wiersz lub kolumna). Idealny do paska nawigacji, wiersza z imieniem i odznaką albo stopki karty z ceną i przyciskiem:
   ```css
   .card-footer {
     display: flex;
     align-items: center;            /* wyrównanie w pionie */
     justify-content: space-between; /* rozsunięcie na przeciwne końce */
     gap: 12px;                      /* odstęp między elementami */
   }
   ```
2. **CSS Grid** (`display: grid`) — układ w **siatce** (wiersze i kolumny). Idealny do listy kart specjalistów:
   ```css
   .cards-grid {
     display: grid;
     grid-template-columns: repeat(2, 1fr); /* 2 równe kolumny */
     gap: 16px;
   }
   ```

> 💡 **Responsywność (`@media`)**: w czystym CSS dopasowanie układu do szerokości ekranu (np. 1 kolumna na telefonie, 2 kolumny na laptopie)
> wymaga zapisania reguły `@media (min-width: 768px) { ... }`. W części 2 zobaczysz, jak Tailwind skraca to do jednego prefiksu `md:`.

### 1.5. Ćwiczenie: karta specjalisty w czystym CSS

W folderze `css-intro` utwórz dwa pliki: **`index.html`** oraz **`style.css`**.

**`index.html`:**

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Karta specjalisty – czysty CSS</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <main class="container">
    <article class="card">
      <div class="card-header">
        <h2 class="card-title">dr Anna Nowak</h2>
        <span class="badge">Online</span>
      </div>

      <p class="card-bio">
        Psychoterapeutka poznawczo-behawioralna z 10-letnim doświadczeniem w pracy z dorosłymi.
      </p>

      <div class="card-footer">
        <span class="price">180 zł <span class="price-unit">/ 50 min</span></span>
        <a href="#" class="btn">Zobacz terminy →</a>
      </div>
    </article>
  </main>
</body>
</html>
```

**`style.css`:**

```css
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
  background-color: #f8fafc;
  color: #1e293b;
}

.container {
  max-width: 480px;
  margin: 40px auto;
  padding: 0 16px;
}

.card {
  background-color: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 12px;
  padding: 20px;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.card-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 8px;
}

.card-title {
  margin: 0;
  font-size: 18px;
  color: #0f172a;
}

.badge {
  background-color: #eef2ff;
  color: #4338ca;
  font-size: 12px;
  font-weight: 500;
  padding: 2px 10px;
  border-radius: 9999px;
}

.card-bio {
  margin: 10px 0 0;
  font-size: 14px;
  line-height: 1.5;
  color: #475569;
}

.card-footer {
  margin-top: 20px;
  padding-top: 12px;
  border-top: 1px solid #f1f5f9;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.price {
  font-size: 14px;
  font-weight: 600;
  color: #0f172a;
}

.price-unit {
  font-weight: 400;
  color: #64748b;
}

.btn {
  display: inline-block;
  background-color: #4f46e5;
  color: #ffffff;
  text-decoration: none;
  font-size: 12px;
  font-weight: 600;
  padding: 6px 12px;
  border-radius: 8px;
}

.btn:hover {
  background-color: #4338ca;
}
```

Otwórz plik `index.html` w przeglądarce i najedź kursorem na przycisk **Zobacz terminy →**.

### 1.6. Podgląd stylów w DevTools (`F12`)

Przeglądarka ma wbudowane narzędzie do podglądu CSS:

1. Kliknij prawym przyciskiem myszy na kartę i wybierz **Zbadaj** (*Inspect*).
2. W panelu po prawej (zakładka **Style** / **Computed**) zobaczysz dokładny rysunek **Box Model** wybranego elementu (kolorowy diagram `margin`, `border`, `padding`, `content`).
3. Możesz odhaczać pojedyncze właściwości CSS albo zmieniać ich wartości na żywo — zmiany działają tylko w pamięci przeglądarki (znikną po odświeżeniu strony), więc to świetny poligon doświadczalny.

✅ **Punkt kontrolny 1:** plik `index.html` otwiera się w przeglądarce jako estetyczna biała karta z odznaką *Online*, ceną i przyciskiem zmieniającym kolor po najechaniu, a w DevTools widzisz jej Box Model.

---

## Część 2: Krótkie wprowadzenie do Tailwind CSS

### 2.1. Idea *utility-first* — dlaczego Tailwind?

W części 1 napisaliśmy **ponad 80 linii** w pliku `style.css` i musieliśmy wymyślić 8 nazw klas (`.card`, `.card-header`, `.card-bio`, `.price-unit`…) dla jednej małej karty.

**Tailwind CSS** odwraca to podejście (*utility-first CSS*):
- zamiast wymyślać własne nazwy klas i przełączać się między plikami `.html` i `.css`,
- **składasz wygląd z gotowych, jednofunkcyjnych klas narzędziowych** wpisywanych bezpośrednio w atrybucie `class="..."`.

Przykład: zamiast pisać własną klasę `.badge` z 5 właściwościami w CSS, piszesz w HTML:

```html
<span class="rounded-full bg-indigo-50 px-2.5 py-0.5 text-xs font-medium text-indigo-700">
  Online
</span>
```

Na pierwszy rzut oka atrybut `class="..."` wydaje się długi, ale po kilku minutach od razu widzisz, jak element wygląda, **bez otwierania osobnego pliku CSS**.

### 2.2. Podłączenie Tailwinda przez CDN

W naszych projektach na zajęciach podłączamy Tailwinda jedną linijką w `<head>`:

```html
<script src="https://cdn.tailwindcss.com"></script>
```

Nie wymaga to instalacji Node.js ani konfiguracji narzędzi budujących (w projektach produkcyjnych używa się kompilatora Tailwind CLI / Vite, ale na potrzeby nauki i prototypowania CDN działa identycznie i od razu).

### 2.3. Jak czytać klasy Tailwinda? (4 proste zasady)

Nie musisz uczyć się nazw klas na pamięć — prawie wszystkie wynikają z 4 prostych reguł:

1. **Skala odstępów (`1` jednostka = `0.25rem` = `4px`)**
   - `p-4` → `padding: 16px`, `px-3` → padding lewy i prawy `12px`, `py-2` → padding górny i dolny `8px`
   - `m-4`, `mt-4` (*margin-top*), `mb-6` (*margin-bottom*), `mx-auto` (wyśrodkowanie w poziomie)
   - `gap-4` → odstęp `16px` między elementami w Flexboxie lub Gridzie
2. **Kolory: `właściwość-kolor-odcień`**
   - Właściwość: `bg-` (tło), `text-` (tekst), `border-` (ramka)
   - Kolor: np. `slate` (chłodna szarość), `indigo`, `emerald` (zieleń), `amber` (bursztyn), `red`
   - Odcień: od **`50`** (bardzo jasny) przez `200`, `500`, `600` aż do **`900`** (bardzo ciemny)
   - Przykłady: `bg-slate-50`, `text-slate-600`, `bg-indigo-600`, `border-slate-200`
3. **Typografia i kształty**
   - Rozmiar tekstu: `text-xs`, `text-sm`, `text-base`, `text-lg`, `text-xl`, `text-2xl`
   - Grubość: `font-normal`, `font-medium`, `font-semibold`, `font-bold`
   - Kształt i ramka: `rounded-lg`, `rounded-xl`, `rounded-full`, `border`, `shadow-sm`
4. **Prefiksy stanowe i responsywne (podejście *mobile-first*)**
   - **Stany:** `hover:bg-indigo-700`, `hover:underline`, `focus:border-indigo-600`
   - **Szerokość ekranu:** klasy bez prefiksu działają na telefonie; prefiksy dokładają zmianę od danej szerokości w górę:
     - `sm:` od `640px`,
     - `md:` od `768px` (np. `grid gap-4 md:grid-cols-2` = 1 kolumna na telefonie, 2 kolumny na tablecie i komputerze!).

### 2.4. Przełożenie 1:1 — ta sama karta w Tailwind CSS

W folderze `css-intro` utwórz nowy plik **`tailwind.html`** — zauważ, że **nie potrzebujemy już pliku `style.css`**,
a użyte klasy to dokładnie ten sam zestaw, który zaraz spotkasz w [labie 5](../lab-05/README.md):

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Karta specjalisty – Tailwind CSS</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="min-h-screen bg-slate-50 text-slate-800">
  <main class="max-w-md mx-auto px-4 py-10">
    <article class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm">
      <div class="flex items-center justify-between gap-2">
        <h2 class="text-lg font-semibold text-slate-900">dr Anna Nowak</h2>
        <span class="rounded-full bg-indigo-50 px-2.5 py-0.5 text-xs font-medium text-indigo-700">
          Online
        </span>
      </div>

      <p class="mt-2 text-sm text-slate-600">
        Psychoterapeutka poznawczo-behawioralna z 10-letnim doświadczeniem w pracy z dorosłymi.
      </p>

      <div class="mt-5 pt-3 border-t border-slate-100 flex items-center justify-between">
        <span class="text-sm font-semibold text-slate-900">
          180 zł <span class="font-normal text-slate-500">/ 50 min</span>
        </span>
        <a href="#"
           class="rounded-lg bg-indigo-600 px-3 py-1.5 text-xs font-semibold text-white hover:bg-indigo-700">
          Zobacz terminy →
        </a>
      </div>
    </article>
  </main>
</body>
</html>
```

Otwórz `tailwind.html` w przeglądarce obok `index.html` — oba pliki wyglądają praktycznie identycznie, a cały styl `tailwind.html` zmieścił się w jednym pliku!

### 2.5. Ściągawka: czysty CSS → Tailwind CSS

Tabela obejmuje klasy, które pojawiają się najczęściej w [labie 5](../lab-05/README.md):

| Czysty CSS | Klasa Tailwind CSS | Co robi? |
|---|---|---|
| `max-width: 56rem; margin: 0 auto;` | `max-w-4xl mx-auto` | wyśrodkowany kontener strony |
| `padding: 20px;` | `p-5` | odstęp wewnętrzny (`5 × 4px`) |
| `padding: 8px 16px;` | `px-4 py-2` | odstęp poziomy `16px`, pionowy `8px` |
| `margin-top: 16px;` / `margin-bottom: 24px;` | `mt-4` / `mb-6` | margines górny / dolny |
| `background-color: #4f46e5; color: #fff;` | `bg-indigo-600 text-white` | kolor tła i tekstu |
| `font-size: 14px; font-weight: 600;` | `text-sm font-semibold` | rozmiar i grubość czcionki |
| `border: 1px solid #e2e8f0; border-radius: 12px;` | `border border-slate-200 rounded-xl` | delikatna ramka i zaokrąglone rogi |
| `display: flex; align-items: center; justify-content: space-between;` | `flex items-center justify-between` | wiersz z elementami po przeciwnych stronach |
| `display: grid; gap: 16px;` + 2 kolumny od `768px` | `grid gap-4 md:grid-cols-2` | responsywna siatka kart |
| `.btn:hover { background-color: #4338ca; }` | `hover:bg-indigo-700` | zmiana koloru po najechaniu |
| `width: 100%;` | `w-full` | pełna szerokość (np. pola formularza) |

> 💡 Jeśli szukasz dowolnej klasy Tailwinda (np. jak zrobić przekreślony tekst albo cień), wpisz nazwę właściwości CSS w wyszukiwarce
> oficjalnej dokumentacji: **[tailwindcss.com/docs](https://tailwindcss.com/docs)**.

✅ **Punkt kontrolny 2:** plik `tailwind.html` wyświetla tę samą kartę specjalisty co `index.html`, bez użycia pliku `style.css`, i potrafisz odczytać znaczenie użytych w nim klas.

---

## Podsumowanie

- [ ] Rozumiem różnicę między HTML (struktura) a CSS (wygląd) oraz działanie selektorów (element, `.klasa`, `#id`).
- [ ] Rozróżniam `padding` (wewnątrz) od `margin` (na zewnątrz) i potrafię podejrzeć Box Model w DevTools (`F12`).
- [ ] Wiem, kiedy użyć Flexboxa (jedna oś), a kiedy Grida (siatka kolumn).
- [ ] Rozumiem podejście *utility-first* w Tailwind CSS, skalę odstępów, nazwy kolorów oraz prefiksy `hover:` i `md:`.
- [ ] Jestem gotowy do pracy z szablonami Django i Tailwind CSS w [labie 5](../lab-05/README.md).

**Zadania utrwalające:** [zadania.md](zadania.md)
**Następny krok:** [Lab 5: HTML, CSS (Tailwind), szablony Django i formularz](../lab-05/README.md)

## Typowe problemy

| Objaw | Rozwiązanie |
|---|---|
| `tailwind.html` nie ma żadnych stylów (zwykła czcionka Times New Roman) | Sprawdź, czy w `<head>` jest dokładnie `<script src="https://cdn.tailwindcss.com"></script>` oraz czy masz dostęp do internetu |
| Zmieniłem kod w VS Code, ale w przeglądarce nic się nie zmieniło | Zapisz plik (`Ctrl + S` / `Cmd + S` — zniknie kropka na karcie w VS Code) i odśwież stronę (`F5` / `Cmd + R`) |
| Jedna klasa Tailwinda nie działa | Sprawdź literówkę (np. `bg-indigo-600`, nie `bg-indigo-60` ani `background-indigo-600`) — nieistniejąca klasa jest po prostu ignorowana bez błędu |
| `md:grid-cols-2` nadal pokazuje 1 kolumnę | Poszerz okno przeglądarki powyżej `768px` (albo zamknij panel DevTools z boku, który zwęża widok strony) |
| Element ma za duży odstęp w środku zamiast na zewnątrz (lub odwrotnie) | Pamiętaj: `p-*` (`padding`) działa **wewnątrz** ramki, a `m-*` (`margin`) **na zewnątrz** |
