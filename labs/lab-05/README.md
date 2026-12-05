# Lab 5: HTML, CSS (Tailwind), szablony Django i formularz

**Cel:** po tych zajęciach aplikacja `konsultacje` ma spójny, nowoczesny wygląd oparty na szablonie bazowym `base.html`
i bibliotece **Tailwind CSS**, a pacjent może w przeglądarce **zarezerwować wolny termin wizyty** oraz **dodać opinię**
o specjaliście za pomocą formularzy `ModelForm` z walidacją i komunikatami powiadomień.

**Kod po labie:** gałąź [`lab-05`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-05)
**Slajdy:** [lab-05](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-05.html)
**Animacja przepływu żądania:** [POST, CSRF i Post/Redirect/Get](https://kropiak.github.io/swps-aplikacje-www-materialy/animations/request-flow.html?scene=lab5)
**Ściągawki:** [django](../../sciagawki/django.md) · [git](../../sciagawki/git.md)

| Część | Czas | Temat |
|---|---|---|
| 1 | 45 min | Dziedziczenie szablonów (`base.html`), Tailwind CSS (CDN) i karty specjalistów z filtrem |
| 2 | 45 min | Widok szczegółów specjalisty: wolne terminy, opinie i komunikaty `messages` |
| 3 | 45 min | Formularze (`ModelForm`): rezerwacja wolnego terminu i dodanie opinii (`POST`, `csrf_token`, `redirect`) |

**Wymagania:** ukończony [lab 4](../lab-04/README.md): działające 4 modele, komenda `python manage.py seed` oraz proste widoki listy i szczegółów specjalisty.

> 📌 **Zanim zaczniesz:** otwórz folder `konsultacje` w VS Code, upewnij się, że w terminalu widzisz **`(.venv)`**,
> a w bazie masz załadowane dane testowe (`python manage.py seed`).

---

## Część 1: Szablony Django (`base.html`) i Tailwind CSS

### 1.1. Dlaczego nie chcemy powtarzać `<head>` w każdym pliku?

Na labie 4 utworzyliśmy dwa pliki: `specialist_list.html` oraz `specialist_detail.html`.
W obu musieliśmy napisać `<!doctype html>`, `<head>`, `<meta charset="utf-8">` i `<body>`.
Gdyby aplikacja miała 20 podstron, a chcielibyśmy dodać na górze pasek nawigacji albo zmienić kolor tła,
musielibyśmy ręcznie edytować 20 plików!

W Django rozwiązuje to **dziedziczenie szablonów**:

1. Tworzymy jeden szablon bazowy **`base.html`** ze wspólnym szkieletem strony (nagłówek, nawigacja, miejsce na powiadomienia, stopka)
   oraz pustymi „okienkami” oznaczonymi `{% block nazwa %}...{% endblock %}`.
2. Wszystkie pozostałe szablony zaczynają się od `{% extends "booking/base.html" %}` i wypełniają tylko swoje bloki `{% block content %}`.

### 1.2. Czym jest Tailwind CSS?

> 💡 **Nowość w CSS lub Tailwind CSS?** Zanim przejdziesz dalej, zajrzyj do krótkiego wprowadzenia
> [Podstawy CSS i Tailwind CSS](../lab-05-css-and-tailwind/README.md) — w ~30 minut omawia selektory, Box Model, Flexbox/Grid oraz logikę klas Tailwinda na przykładzie karty specjalisty.

Zamiast pisać osobny plik `.css` i wymyślać nazwy klas w stylu `.specialist-card-wrapper`, użyjemy **Tailwind CSS** —
najpopularniejszej biblioteki klas narzędziowych (*utility-first CSS*). Wpisujesz gotowe klasy bezpośrednio w atrybucie `class="..."`:

| Klasa Tailwind | Co robi? |
|---|---|
| `max-w-4xl mx-auto px-4` | wyśrodkowany kontener o maksymalnej szerokości i bocznych odstępach |
| `bg-slate-50`, `bg-white`, `bg-indigo-600` | kolor tła (jasnoszary, biały, indygo) |
| `text-sm`, `text-xl`, `font-bold`, `text-slate-700` | rozmiar, grubość i kolor tekstu |
| `p-5`, `mt-4`, `mb-6` | odstęp wewnętrzny (*padding*) i zewnętrzny (*margin-top*, *margin-bottom*) |
| `rounded-xl border border-slate-200 shadow-sm` | zaokrąglone rogi, delikatna ramka i cień (wygląd karty) |
| `grid gap-4 md:grid-cols-2` | siatka z odstępem, na szerszych ekranach 2 kolumny obok siebie |
| `flex items-center justify-between` | ułożenie elementów w jednym wierszu po przeciwnych stronach |

Na potrzebę zajęć podłączymy Tailwinda jedną linijką `<script src="https://cdn.tailwindcss.com"></script>` w `base.html` (bez konieczności instalacji Node.js).

### 1.3. Tworzymy szablon bazowy `booking/templates/booking/base.html`

Utwórz plik `booking/templates/booking/base.html`:

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{% block title %}Konsultacje psychologiczne{% endblock %}</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="min-h-screen bg-slate-50 text-slate-800 flex flex-col">
  <header class="bg-white border-b border-slate-200">
    <div class="max-w-4xl mx-auto px-4 py-4 flex items-center justify-between">
      <a href="{% url 'booking:specialist_list' %}" class="text-xl font-bold text-indigo-700">
        Konsultacje
      </a>
      <nav class="flex items-center gap-4 text-sm font-medium">
        <a href="{% url 'booking:specialist_list' %}" class="text-slate-600 hover:text-indigo-700">
          Specjaliści
        </a>
        <a href="/admin/" class="text-slate-500 hover:text-slate-800">
          Panel admina
        </a>
      </nav>
    </div>
  </header>

  <main class="max-w-4xl w-full mx-auto px-4 py-8 flex-1">
    {% if messages %}
      <div class="mb-6 space-y-2">
        {% for message in messages %}
          <div class="rounded-lg border border-emerald-300 bg-emerald-50 px-4 py-3 text-sm text-emerald-800">
            {{ message }}
          </div>
        {% endfor %}
      </div>
    {% endif %}

    {% block content %}{% endblock %}
  </main>

  <footer class="border-t border-slate-200 bg-white py-4 text-center text-xs text-slate-400">
    Projektowanie aplikacji webowych · SWPS 2026/2027
  </footer>
</body>
</html>
```

Zwróć uwagę na sekcję `{% if messages %}` nad `{% block content %}`: to miejsce, w którym w części 3 pojawią się zielone paski z potwierdzeniem po zarezerwowaniu wizyty lub dodaniu opinii!

### 1.4. Lista specjalistów z filtrem trybu pracy

Dodajmy w widoku `specialist_list` w `booking/views.py` obsługę filtrowania po parametrze `?mode=...` z paska adresu:

```python
def specialist_list(request: HttpRequest) -> HttpResponse:
    specialists = Specialist.objects.prefetch_related("specializations").all()
    selected_mode = request.GET.get("mode", "")
    if selected_mode in {"online", "stacjonarnie", "hybrydowo"}:
        specialists = specialists.filter(mode=selected_mode)
    return render(
        request,
        "booking/specialist_list.html",
        {
            "specialists": specialists,
            "selected_mode": selected_mode,
        },
    )
```

Teraz zastąp zawartość pliku `booking/templates/booking/specialist_list.html` wersją dziedziczącą po `base.html`:

```html
{% extends "booking/base.html" %}

{% block title %}Nasi specjaliści | Konsultacje{% endblock %}

{% block content %}
  <div class="mb-6 flex flex-col sm:flex-row sm:items-center sm:justify-between gap-4">
    <div>
      <h1 class="text-2xl font-bold text-slate-900">Nasi specjaliści</h1>
      <p class="text-sm text-slate-600">
        Wybierz specjalistę, aby sprawdzić wolne terminy i zarezerwować konsultację.
      </p>
    </div>

    <div class="flex flex-wrap gap-2 text-xs font-medium">
      <a href="{% url 'booking:specialist_list' %}"
         class="rounded-full px-3 py-1.5 {% if not selected_mode %}bg-indigo-600 text-white{% else %}bg-white border border-slate-300 text-slate-700 hover:bg-slate-100{% endif %}">
        Wszyscy
      </a>
      <a href="?mode=online"
         class="rounded-full px-3 py-1.5 {% if selected_mode == 'online' %}bg-indigo-600 text-white{% else %}bg-white border border-slate-300 text-slate-700 hover:bg-slate-100{% endif %}">
        Online
      </a>
      <a href="?mode=stacjonarnie"
         class="rounded-full px-3 py-1.5 {% if selected_mode == 'stacjonarnie' %}bg-indigo-600 text-white{% else %}bg-white border border-slate-300 text-slate-700 hover:bg-slate-100{% endif %}">
        Stacjonarnie
      </a>
      <a href="?mode=hybrydowo"
         class="rounded-full px-3 py-1.5 {% if selected_mode == 'hybrydowo' %}bg-indigo-600 text-white{% else %}bg-white border border-slate-300 text-slate-700 hover:bg-slate-100{% endif %}">
        Hybrydowo
      </a>
    </div>
  </div>

  <div class="grid gap-4 md:grid-cols-2">
    {% for specialist in specialists %}
      <article class="rounded-xl border border-slate-200 bg-white p-5 shadow-sm flex flex-col justify-between">
        <div>
          <div class="flex items-start justify-between gap-2">
            <h2 class="text-lg font-semibold text-slate-900">
              <a href="{% url 'booking:specialist_detail' specialist.pk %}" class="hover:text-indigo-600">
                {{ specialist.first_name }} {{ specialist.last_name }}
              </a>
            </h2>
            <span class="rounded-full bg-indigo-50 px-2.5 py-0.5 text-xs font-medium text-indigo-700">
              {{ specialist.get_mode_display }}
            </span>
          </div>

          {% if specialist.bio %}
            <p class="mt-2 text-sm text-slate-600">{{ specialist.bio|truncatewords:18 }}</p>
          {% endif %}

          <div class="mt-3 flex flex-wrap gap-1.5">
            {% for spec in specialist.specializations.all %}
              <span class="rounded-md bg-slate-100 px-2 py-0.5 text-xs text-slate-700">
                {{ spec.name }}
              </span>
            {% endfor %}
          </div>
        </div>

        <div class="mt-5 pt-3 border-t border-slate-100 flex items-center justify-between">
          <span class="text-sm font-semibold text-slate-900">
            {{ specialist.price }} zł <span class="font-normal text-slate-500">/ 50 min</span>
          </span>
          <a href="{% url 'booking:specialist_detail' specialist.pk %}"
             class="rounded-lg bg-indigo-600 px-3 py-1.5 text-xs font-semibold text-white hover:bg-indigo-700">
            Zobacz terminy →
          </a>
        </div>
      </article>
    {% empty %}
      <div class="col-span-2 rounded-xl border border-slate-200 bg-white p-8 text-center text-sm text-slate-500">
        Brak specjalistów spełniających kryteria. Uruchom <code>python manage.py seed</code>.
      </div>
    {% endfor %}
  </div>
{% endblock %}
```

> 💡 Zauważ filtr `{{ specialist.bio|truncatewords:18 }}`: w szablonach Django znak `|` (*pipe*) przepuszcza wartość przez filtr
> — tutaj skraca długi opis do maksymalnie 18 słów na karcie listy!

Uruchom `python manage.py runserver` i odśwież **http://127.0.0.1:8000/**. Przetestuj przyciski *Wszyscy / Online / Stacjonarnie / Hybrydowo*.

Zapisz pierwszy krok w gicie:

```bash
git add booking/templates/booking/base.html booking/templates/booking/specialist_list.html booking/views.py
git commit -m "Dodaj szablon bazowy base.html z Tailwind CSS i ostyluj listę specjalistów"
```

✅ **Punkt kontrolny 1:** strona główna wyświetla pasek nawigacji, siatkę kart specjalistów w 2 kolumnach oraz działający filtr trybu pracy.

---

## Część 2: Widok szczegółów specjalisty

### 2.1. Przebudowa `booking/templates/booking/specialist_detail.html`

Strona szczegółów specjalisty nadal ma stary wygląd z labu 4. Przebudujmy ją tak, aby również dziedziczyła po `booking/base.html`
i prezentowała w czytelnych kartach:

1. dane specjalisty (imię, nazwisko, tryb pracy, cena, pełny biogram, specjalizacje),
2. listę wolnych terminów (`free_appointments`),
3. listę opinii pacjentów (`reviews`) wraz z liczbą opinii `{{ reviews|length }}`.

Otwórz `booking/templates/booking/specialist_detail.html` i zastąp jego zawartość:

```html
{% extends "booking/base.html" %}

{% block title %}{{ specialist }} | Konsultacje{% endblock %}

{% block content %}
  <div class="mb-4">
    <a href="{% url 'booking:specialist_list' %}" class="text-sm font-medium text-indigo-600 hover:underline">
      ← Powrót do listy specjalistów
    </a>
  </div>

  <section class="rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
    <div class="flex flex-col sm:flex-row sm:items-center sm:justify-between gap-2">
      <h1 class="text-2xl font-bold text-slate-900">
        {{ specialist.first_name }} {{ specialist.last_name }}
      </h1>
      <div class="flex items-center gap-2">
        <span class="rounded-full bg-indigo-50 px-3 py-1 text-xs font-medium text-indigo-700">
          {{ specialist.get_mode_display }}
        </span>
        <span class="rounded-full bg-slate-100 px-3 py-1 text-xs font-semibold text-slate-800">
          {{ specialist.price }} zł / 50 min
        </span>
      </div>
    </div>

    {% if specialist.bio %}
      <p class="mt-4 text-sm leading-relaxed text-slate-700">{{ specialist.bio }}</p>
    {% endif %}

    <div class="mt-4 flex flex-wrap gap-1.5">
      {% for spec in specialist.specializations.all %}
        <span class="rounded-md bg-slate-100 px-2.5 py-1 text-xs text-slate-700">
          {{ spec.name }}
        </span>
      {% empty %}
        <span class="text-xs text-slate-400">Brak przypisanych specjalizacji.</span>
      {% endfor %}
    </div>
  </section>

  <section class="mt-8">
    <h2 class="text-lg font-semibold text-slate-900 mb-3">Wolne terminy</h2>
    <div class="space-y-2">
      {% for appointment in free_appointments %}
        <div class="rounded-lg border border-slate-200 bg-white px-4 py-3 flex items-center justify-between">
          <span class="text-sm font-medium text-slate-800">
            📅 {{ appointment.starts_at|date:"d.m.Y (l), H:i" }}
          </span>
          <span class="text-xs font-medium text-emerald-700">Wolny termin</span>
        </div>
      {% empty %}
        <p class="rounded-lg border border-slate-200 bg-white p-4 text-sm text-slate-500">
          Brak wolnych terminów u tego specjalisty.
        </p>
      {% endfor %}
    </div>
  </section>

  <section class="mt-8">
    <h2 class="text-lg font-semibold text-slate-900 mb-3">
      Opinie pacjentów ({{ reviews|length }})
    </h2>
    <div class="space-y-3">
      {% for review in reviews %}
        <div class="rounded-lg border border-slate-200 bg-white p-4">
          <div class="flex items-center justify-between text-xs text-slate-500">
            <strong class="text-sm text-slate-800">{{ review.author_name }}</strong>
            <span>Ocena: <strong class="text-amber-600">{{ review.rating }}/5</strong> · {{ review.created_at|date:"d.m.Y" }}</span>
          </div>
          {% if review.comment %}
            <p class="mt-2 text-sm text-slate-700">{{ review.comment }}</p>
          {% endif %}
        </div>
      {% empty %}
        <p class="rounded-lg border border-slate-200 bg-white p-4 text-sm text-slate-500">
          Ten specjalista nie ma jeszcze opinii. Bądź pierwszą osobą, która wystawi ocenę!
        </p>
      {% endfor %}
    </div>
  </section>
{% endblock %}
```

> 💡 Filtr `|date:"d.m.Y (l), H:i"` formatuje datę, a ponieważ w `config/settings.py` ustawiliśmy `LANGUAGE_CODE = "pl"`,
> symbol `l` (małe L) automatycznie wypisuje polską nazwę dnia tygodnia (np. *wtorek*, *środa*)!

Sprawdź stronę `/specialists/1/` w przeglądarce i zatwierdź krok w gicie:

```bash
git add booking/templates/booking/specialist_detail.html
git commit -m "Rozbuduj widok szczegółów specjalisty z wolnymi terminami i opiniami"
```

✅ **Punkt kontrolny 2:** strona szczegółów specjalisty korzysta z `base.html` i prezentuje kartę profilu, wolne terminy z dniem tygodnia oraz listę opinii.

---

## Część 3: Formularze (`ModelForm`): rezerwacja wizyty i dodawanie opinii

### 3.1. `GET` kontra `POST`, `csrf_token` i przekierowanie (`redirect`)

Dotąd nasza aplikacja obsługiwała wyłącznie żądania **`GET`** (pobieranie i czytanie stron).
Gdy użytkownik wypełnia formularz i klika „Zapisz”, przeglądarka wysyła żądanie **`POST`** z wpisanymi danymi:

```text
1. GET  /appointments/1/book/  ──► Django wyświetla pusty formularz rezerwacji
2. POST /appointments/1/book/  ──► Django sprawdza poprawność danych (form.is_valid()):
   • jeśli są błędy    ──► ponownie wyświetla formularz z komunikatami błędów
   • jeśli wszystko OK ──► zapisuje w bazie + dodaje komunikat (messages.success)
                       ──► zwraca przekierowanie (redirect) na profil specjalisty!
```

Trzy żelazne zasady formularzy w Django:

1. **`method="post"`**: każdy formularz zmieniający stan bazy danych musi używać metody `POST`.
2. **`{% csrf_token %}`**: wewnątrz każdego `<form method="post">` umieszczamy znacznik `{% csrf_token %}`.
   Chroni on przed atakiem CSRF (*Cross-Site Request Forgery* — wysłaniem formularza z obcej strony w imieniu użytkownika).
3. **`redirect(...)` po zapisie (*Post/Redirect/Get*)**: po udanym zapisie zawsze robimy przekierowanie,
   dzięki czemu odświeżenie strony w przeglądarce (**F5**) nie wyśle formularza drugi raz!

### 3.2. Tworzymy `booking/forms.py` (`ModelForm`)

Zamiast ręcznie pisać każde pole `<input>` w HTML i ręcznie wyciągać dane z `request.POST`, użyjemy klasy **`forms.ModelForm`**.
Django wygeneruje pola formularza bezpośrednio na podstawie naszych modeli `Appointment` i `Review`!

Utwórz nowy plik `booking/forms.py`:

```python
from django import forms

from .models import Appointment, Review

INPUT_CLASSES = (
    "w-full rounded-lg border border-slate-300 px-3 py-2 text-sm "
    "focus:border-indigo-600 focus:outline-none"
)


class BookingForm(forms.ModelForm):
    class Meta:
        model = Appointment
        fields = ["patient_name", "patient_email", "notes"]
        labels = {
            "patient_name": "Imię i nazwisko pacjenta",
            "patient_email": "Adres e-mail",
            "notes": "Dodatkowe informacje (opcjonalnie)",
        }
        widgets = {
            "patient_name": forms.TextInput(attrs={"class": INPUT_CLASSES}),
            "patient_email": forms.EmailInput(attrs={"class": INPUT_CLASSES}),
            "notes": forms.Textarea(attrs={"class": INPUT_CLASSES, "rows": 3}),
        }

    def __init__(self, *args, **kwargs) -> None:
        super().__init__(*args, **kwargs)
        self.fields["patient_name"].required = True
        self.fields["patient_email"].required = True


class ReviewForm(forms.ModelForm):
    class Meta:
        model = Review
        fields = ["author_name", "rating", "comment"]
        labels = {
            "author_name": "Twoje imię lub podpis",
            "rating": "Ocena (1–5)",
            "comment": "Komentarz (opcjonalnie)",
        }
        widgets = {
            "author_name": forms.TextInput(attrs={"class": INPUT_CLASSES}),
            "rating": forms.NumberInput(
                attrs={"class": INPUT_CLASSES, "min": 1, "max": 5}
            ),
            "comment": forms.Textarea(attrs={"class": INPUT_CLASSES, "rows": 3}),
        }

    def clean_rating(self) -> int:
        rating = self.cleaned_data["rating"]
        if not 1 <= rating <= 5:
            raise forms.ValidationError("Ocena musi być liczbą od 1 do 5.")
        return rating
```

Co warto zauważyć w `booking/forms.py`?

- W `BookingForm` w metodzie `__init__` ustawiliśmy `required = True` dla `patient_name` i `patient_email`.
  W modelu `Appointment` pola te mają `blank=True` (bo wolny termin nie ma jeszcze pacjenta), ale w momencie rezerwacji pacjent musi je wypełnić!
- W `ReviewForm` metoda **`clean_rating(self)`** to własna reguła walidacji pola `rating`: jeśli ktoś spróbuje przesłać ocenę spoza przedziału `1..5`,
  Django odrzuci formularz z czytelnym polskim komunikatem błędu.

### 3.3. Obsługa formularzy w `booking/views.py` i `booking/urls.py`

Otwórz `booking/views.py` i zaktualizuj plik tak, aby:
- `specialist_detail` obsługiwał również dodawanie opinii (`ReviewForm`),
- nowa funkcja `book_appointment` obsługiwała rezerwację wybranego wolnego terminu (`BookingForm`).

```python
from django.contrib import messages
from django.http import HttpRequest, HttpResponse
from django.shortcuts import get_object_or_404, redirect, render

from .forms import BookingForm, ReviewForm
from .models import Appointment, Specialist


def specialist_list(request: HttpRequest) -> HttpResponse:
    specialists = Specialist.objects.prefetch_related("specializations").all()
    selected_mode = request.GET.get("mode", "")
    if selected_mode in {"online", "stacjonarnie", "hybrydowo"}:
        specialists = specialists.filter(mode=selected_mode)
    return render(
        request,
        "booking/specialist_list.html",
        {
            "specialists": specialists,
            "selected_mode": selected_mode,
        },
    )


def specialist_detail(request: HttpRequest, pk: int) -> HttpResponse:
    specialist = get_object_or_404(Specialist, pk=pk)
    free_appointments = specialist.appointments.filter(status="free").order_by(
        "starts_at"
    )
    reviews = specialist.reviews.order_by("-created_at")

    if request.method == "POST":
        form = ReviewForm(request.POST)
        if form.is_valid():
            review = form.save(commit=False)
            review.specialist = specialist
            review.save()
            messages.success(request, "Dziękujemy! Twoja opinia została dodana.")
            return redirect("booking:specialist_detail", pk=specialist.pk)
    else:
        form = ReviewForm(initial={"rating": 5})

    return render(
        request,
        "booking/specialist_detail.html",
        {
            "specialist": specialist,
            "free_appointments": free_appointments,
            "reviews": reviews,
            "review_form": form,
        },
    )


def book_appointment(request: HttpRequest, pk: int) -> HttpResponse:
    appointment = get_object_or_404(Appointment, pk=pk, status="free")

    if request.method == "POST":
        form = BookingForm(request.POST, instance=appointment)
        if form.is_valid():
            booked = form.save(commit=False)
            booked.status = "booked"
            booked.save()
            termin = booked.starts_at.strftime("%Y-%m-%d %H:%M")
            messages.success(
                request,
                f"Wizyta u specjalisty {booked.specialist} ({termin}) została zarezerwowana!",
            )
            return redirect("booking:specialist_detail", pk=booked.specialist.pk)
    else:
        form = BookingForm(instance=appointment)

    return render(
        request,
        "booking/book_appointment.html",
        {
            "appointment": appointment,
            "specialist": appointment.specialist,
            "form": form,
        },
    )
```

> 💡 **Po co jest `form.save(commit=False)`?**
> Tworzy (lub aktualizuje) obiekt modelu w pamięci Pythona na podstawie pól formularza, ale **jeszcze nie wysyła go do bazy danych**.
> Dzięki temu możemy przed `save()` dopisać brakujące informacje, których użytkownik nie wybierał sam w formularzu:
> `review.specialist = specialist` albo `booked.status = "booked"`.

Teraz dopisz nową ścieżkę w `booking/urls.py`:

```python
from django.urls import path

from . import views

app_name = "booking"

urlpatterns = [
    path("", views.specialist_list, name="specialist_list"),
    path("specialists/<int:pk>/", views.specialist_detail, name="specialist_detail"),
    path(
        "appointments/<int:pk>/book/",
        views.book_appointment,
        name="book_appointment",
    ),
]
```

### 3.4. Szablon rezerwacji i formularz opinii

**1. Utwórz szablon `booking/templates/booking/book_appointment.html`:**

```html
{% extends "booking/base.html" %}

{% block title %}Rezerwacja wizyty | Konsultacje{% endblock %}

{% block content %}
  <div class="mb-4">
    <a href="{% url 'booking:specialist_detail' specialist.pk %}" class="text-sm font-medium text-indigo-600 hover:underline">
      ← Powrót do profilu specjalisty
    </a>
  </div>

  <div class="max-w-xl rounded-xl border border-slate-200 bg-white p-6 shadow-sm">
    <h1 class="text-xl font-bold text-slate-900">Rezerwacja konsultacji</h1>
    <p class="mt-1 text-sm text-slate-600">
      Specjalista: <strong>{{ specialist }}</strong> ({{ specialist.get_mode_display }}, {{ specialist.price }} zł)<br>
      Termin: <strong>{{ appointment.starts_at|date:"d.m.Y (l), H:i" }}</strong>
    </p>

    <form method="post" class="mt-6 space-y-4">
      {% csrf_token %}

      {% for field in form %}
        <div>
          <label for="{{ field.id_for_label }}" class="block text-sm font-medium text-slate-700 mb-1">
            {{ field.label }}
          </label>
          {{ field }}
          {% if field.errors %}
            <p class="mt-1 text-xs text-red-600">{{ field.errors|striptags }}</p>
          {% endif %}
        </div>
      {% endfor %}

      <div class="pt-2 flex items-center gap-3">
        <button type="submit"
                class="rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white hover:bg-indigo-700">
          Potwierdź rezerwację
        </button>
        <a href="{% url 'booking:specialist_detail' specialist.pk %}"
           class="text-sm text-slate-500 hover:text-slate-800">
          Anuluj
        </a>
      </div>
    </form>
  </div>
{% endblock %}
```

**2. W pliku `booking/templates/booking/specialist_detail.html` wprowadź dwie rzeczy:**

- w sekcji **Wolne terminy** zamień napis `<span class="text-xs font-medium text-emerald-700">Wolny termin</span>` na zielony przycisk prowadzący do formularza rezerwacji:

  ```html
  <a href="{% url 'booking:book_appointment' appointment.pk %}"
     class="rounded-lg bg-emerald-600 px-3 py-1.5 text-xs font-semibold text-white hover:bg-emerald-700">
    Zarezerwuj
  </a>
  ```

- na końcu sekcji **Opinie pacjentów** (tuż przed zamykającym `</section>` i `{% endblock %}`) dopisz kartę z formularzem `review_form`:

  ```html
      <div class="mt-6 rounded-xl border border-slate-200 bg-white p-5">
        <h3 class="text-base font-semibold text-slate-900 mb-4">Dodaj opinię</h3>
        <form method="post" class="space-y-4">
          {% csrf_token %}

          {% for field in review_form %}
            <div>
              <label for="{{ field.id_for_label }}" class="block text-sm font-medium text-slate-700 mb-1">
                {{ field.label }}
              </label>
              {{ field }}
              {% if field.errors %}
                <p class="mt-1 text-xs text-red-600">{{ field.errors|striptags }}</p>
              {% endif %}
            </div>
          {% endfor %}

          <button type="submit"
                  class="rounded-lg bg-indigo-600 px-4 py-2 text-sm font-semibold text-white hover:bg-indigo-700">
            Zapisz opinię
          </button>
        </form>
      </div>
  ```

### 3.5. Przetestuj pełny przepływ rezerwacji i opinii!

1. Wejdź na **http://127.0.0.1:8000/** i kliknij wybranego specjalistę.
2. Kliknij zielony przycisk **Zarezerwuj** przy wolnym terminie:
   - wypełnij imię i nazwisko, e-mail oraz notatkę i kliknij **Potwierdź rezerwację**,
   - zostajesz przekierowany z powrotem na profil specjalisty, na górze pojawia się zielony komunikat *„Wizyta u specjalisty ... została zarezerwowana!”*,
   - zarezerwowany termin **zniknął z listy wolnych terminów** (a w `/admin/booking/appointment/` widać go ze statusem *Zarezerwowany* i Twoimi danymi!).
3. Przewiń na dół profilu specjalisty, wypełnij formularz **Dodaj opinię** i kliknij **Zapisz opinię** — Twoja opinia pojawia się od razu na górze listy opinii!

Zatrzymaj serwer (**Ctrl + C**), zatwierdź zmiany i wyślij na GitHuba:

```bash
git status
git add booking/
git commit -m "Dodaj formularze rezerwacji wizyty i wystawiania opinii (ModelForm)"
git push
```

✅ **Punkt kontrolny 3:** rezerwacja terminu zmienia jego status w bazie na `booked`, wyświetla powiadomienie `messages.success`,
a formularz na stronie specjalisty pozwala dodać nową opinię do bazy.

---

## Podsumowanie

- [ ] Utworzyłem szablon bazowy `base.html` z Tailwind CSS i rozumiem mechanizm `{% extends %}` oraz `{% block %}`.
- [ ] Ostylowałem listę specjalistów i widok szczegółów oraz dodałem filtrowanie po trybie pracy (`?mode=...`).
- [ ] Rozumiem różnicę między żądaniem `GET` a `POST`, rolę `{% csrf_token %}` oraz wzorzec *Post/Redirect/Get*.
- [ ] Zdefiniowałem formularze `BookingForm` i `ReviewForm` (`ModelForm`) w `booking/forms.py`.
- [ ] Zaimplementowałem rezerwację wolnego terminu i dodawanie opinii z komunikatami `messages.success`.

**Zadania po labie:** [zadania.md](zadania.md)

## Typowe problemy

| Objaw | Rozwiązanie |
|---|---|
| `Forbidden (403): CSRF verification failed` | Wewnątrz znacznika `<form method="post">` zapomniałeś dopisać `{% csrf_token %}` |
| Klikam „Zapisz”, strona się przeładowuje, ale nic nie zapisuje się w bazie | Sprawdź dwie rzeczy: 1) czy `<form>` ma atrybut `method="post"` (domyślnie jest `get`!), 2) czy przycisk ma `type="submit"` |
| `Invalid block tag ... expected 'endblock'` | Niezamknięty znacznik `{% if %}`, `{% for %}` lub `{% block %}` w pliku szablonu `.html` |
| `NoReverseMatch at /specialists/1/` dla `'book_appointment'` | Sprawdź, czy w `booking/urls.py` dodałeś ścieżkę z `name="book_appointment"` przyjmującą `<int:pk>` |
| Brak stylów (biała strona ze zwykłą czcionką Times New Roman) | Sprawdź, czy plik szablonu ma w pierwszej linii `{% extends "booking/base.html" %}`, a w `base.html` jest poprawny tag `<script src="https://cdn.tailwindcss.com"></script>` (wymaga połączenia z internetem) |
