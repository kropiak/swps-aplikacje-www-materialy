# Lab 4: Model domeny, panel admina, widoki i routing

**Cel:** po tych zajęciach masz kompletny model danych aplikacji `konsultacje` (4 powiązane modele:
`Specialization`, `Specialist`, `Appointment`, `Review`), własną komendę `python manage.py seed` ładującą dane startowe,
wygodny panel `/admin/` z wyszukiwarką, filtrami i tabelami podrzędnymi oraz dwie pierwsze strony WWW
(listę specjalistów i kartę specjalisty).

**Kod po labie:** gałąź [`lab-04`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-04)
**Slajdy:** [lab-04](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-04.html)
**Animacja przepływu żądania:** [GET i architektura MVT](https://kropiak.github.io/swps-aplikacje-www-materialy/animations/request-flow.html?scene=lab4)
**Ściągawki:** [django](../../sciagawki/django.md) · [git](../../sciagawki/git.md)

| Część | Czas | Temat |
|---|---|---|
| 1 | 45 min | Rozbudowa domeny: `Appointment` i `Review`, relacja `ForeignKey`, komenda `manage.py seed` |
| 2 | 45 min | Dostosowanie `admin.py`: kolumny, filtry, wyszukiwarka i widoki zagnieżdżone (`inlines`) |
| 3 | 45 min | Pierwsze widoki, routing (`urls.py`) i proste szablony HTML |

**Wymagania:** ukończony [lab 3](../lab-03/README.md): działający projekt `config` z aplikacją `booking` oraz modelami `Specialization` i `Specialist`.

> 📌 **Zanim zaczniesz:** otwórz folder `konsultacje` w VS Code i upewnij się, że w terminalu widzisz **`(.venv)`**.

---

## Część 1: Pełny model domeny i dane startowe (`seed`)

### 1.1. Relacja jeden-do-wielu (`ForeignKey`)

Na labie 3 poznaliśmy relację **wiele-do-wielu** (`ManyToManyField`): specjalista może mieć wiele specjalizacji,
a specjalizacja wielu specjalistów.

Dziś dodamy dwa kolejne modele: **termin wizyty** (`Appointment`) oraz **opinię pacjenta** (`Review`).
Tutaj relacja jest inna:

- jeden specjalista ma **wiele** terminów wizyt, ale konkretny termin należy do **jednego** specjalisty,
- jeden specjalista ma **wiele** opinii, ale konkretna opinia dotyczy **jednego** specjalisty.

To relacja **jeden-do-wielu** (*one-to-many*), najczęstsza w bazach danych. W Django zapisujemy ją polem **`ForeignKey`**
(klucz obcy) po stronie „wielu” (czyli wewnątrz `Appointment` oraz `Review`).

Pełny schemat naszych 4 modeli wygląda tak:

```text
┌────────────────────┐      M : N       ┌────────────────────┐
│   Specialization   │ ◄──────────────► │     Specialist     │
├────────────────────┤                  ├────────────────────┤
│ id                 │                  │ id                 │
│ name               │                  │ first_name         │
└────────────────────┘                  │ last_name          │
                                        │ bio, mode, price   │
                                        └─────────▲──────────┘
                                                  │ 1
                         ┌────────────────────────┴────────────────────────┐
                         │ N (ForeignKey)                                  │ N (ForeignKey)
              ┌──────────┴───────────┐                          ┌──────────┴───────────┐
              │     Appointment      │                          │        Review        │
              ├──────────────────────┤                          ├──────────────────────┤
              │ id                   │                          │ id                   │
              │ specialist           │                          │ specialist           │
              │ starts_at            │                          │ author_name          │
              │ status (free/booked) │                          │ rating (1–5)         │
              │ patient_name         │                          │ comment              │
              │ patient_email, notes │                          │ created_at           │
              └──────────────────────┘                          └──────────────────────┘
```

> 💡 **Dlaczego `Appointment` łączy wolny termin z rezerwacją?**
> Dopóki nikt się nie zapisał, termin ma `status="free"`, a pola `patient_name` i `patient_email` są puste.
> Gdy pacjent rezerwuje wizytę, wpisujemy jego dane i zmieniamy status na `"booked"`.
> Dzięki temu unikamy skomplikowanego synchronizowania dwóch osobnych tabel (`Slot` + `Booking`).

### 1.2. Dopisujemy `Appointment` i `Review` w `booking/models.py`

Otwórz `booking/models.py` i pod klasą `Specialist` dopisz dwie nowe klasy:

```python
class Appointment(models.Model):
    STATUS_CHOICES = [
        ("free", "Wolny"),
        ("booked", "Zarezerwowany"),
        ("cancelled", "Odwołany"),
    ]

    specialist = models.ForeignKey(
        Specialist,
        on_delete=models.CASCADE,
        related_name="appointments",
    )
    starts_at = models.DateTimeField()
    patient_name = models.CharField(max_length=100, blank=True)
    patient_email = models.EmailField(blank=True)
    notes = models.TextField(blank=True)
    status = models.CharField(
        max_length=20,
        choices=STATUS_CHOICES,
        default="free",
    )

    @property
    def is_free(self) -> bool:
        return self.status == "free"

    def __str__(self) -> str:
        termin = self.starts_at.strftime("%Y-%m-%d %H:%M")
        return f"{self.specialist} – {termin} ({self.get_status_display()})"


class Review(models.Model):
    specialist = models.ForeignKey(
        Specialist,
        on_delete=models.CASCADE,
        related_name="reviews",
    )
    author_name = models.CharField(max_length=80)
    rating = models.PositiveSmallIntegerField()
    comment = models.TextField(blank=True)
    created_at = models.DateTimeField(auto_now_add=True)

    def __str__(self) -> str:
        return f"{self.specialist} – {self.rating}/5 ({self.author_name})"
```

Zwróć uwagę na nowe elementy:

| Element | Znaczenie |
|---|---|
| `ForeignKey(Specialist, on_delete=models.CASCADE, ...)` | powiązanie z jednym specjalistą; `CASCADE` oznacza: jeśli usuniemy specjalistę, baza automatycznie usunie też jego terminy i opinie |
| `related_name="appointments"` | pozwala pytać od strony specjalisty: `anna.appointments.all()` |
| `DateTimeField()` | data i godzina (np. `2026-11-15 10:00`); przy `auto_now_add=True` Django samo wpisuje chwilę utworzenia rekordu |
| `EmailField(blank=True)` | tekst ze sprawdzaniem poprawności adresu e-mail |
| `PositiveSmallIntegerField()` | mała liczba całkowita nieujemna (ocena 1–5) |
| `self.get_status_display()` | metoda generowana automatycznie przez Django dla każdego pola z `choices`: zwraca polską etykietę (np. `"Wolny"`) zamiast wartości z bazy (`"free"`) |
| `@property def is_free(self)` | pomocnicza właściwość: możemy pisać czytelne `appointment.is_free` zamiast `appointment.status == "free"` |

### 1.3. Migracja bazy danych

Wygeneruj i zastosuj nową migrację:

```bash
python manage.py makemigrations
python manage.py migrate
```

Powstał plik `booking/migrations/0002_appointment_review.py`, a w bazie pojawiły się dwie nowe tabele.

### 1.4. Własna komenda `python manage.py seed`

Plik `db.sqlite3` jest w `.gitignore`. Gdy pobierzesz projekt na drugim komputerze (albo gdy kolega z zespołu sklonuje repozytorium),
baza po `migrate` jest pusta. Wpisywanie za każdym razem kilkunastu rekordów ręcznie w `/admin/` byłoby stratą czasu.

Dlatego w projektach Django tworzy się **komendę seedującą** (`python manage.py seed`), która jednym poleceniem napełnia bazę zestawem realistycznych danych testowych.

Własne komendy `manage.py` umieszcza się w folderze `booking/management/commands/`. Utwórz tę strukturę wraz z pustymi plikami `__init__.py` (oznaczają pakiety Pythona) i plikiem `seed.py`:

```text
booking/
├── management/
│   ├── __init__.py
│   └── commands/
│       ├── __init__.py
│       └── seed.py
```

W terminalu:

💻 Windows (PowerShell):
```powershell
mkdir booking\management\commands
New-Item booking\management\__init__.py, booking\management\commands\__init__.py, booking\management\commands\seed.py
```

🍎 macOS (zsh):
```bash
mkdir -p booking/management/commands
touch booking/management/__init__.py booking/management/commands/__init__.py booking/management/commands/seed.py
```

Otwórz plik `booking/management/commands/seed.py` i wklej:

```python
"""Komenda ładująca przykładowe dane do bazy: python manage.py seed."""

from datetime import timedelta

from django.core.management.base import BaseCommand
from django.utils import timezone

from booking.models import Appointment, Review, Specialist, Specialization


class Command(BaseCommand):
    help = "Ładuje przykładowych specjalistów, specjalizacje, terminy i opinie."

    def handle(self, *args, **options) -> None:
        cbt, _ = Specialization.objects.get_or_create(
            name="Terapia poznawczo-behawioralna"
        )
        dzieci, _ = Specialization.objects.get_or_create(
            name="Psychologia dziecięca"
        )
        pary, _ = Specialization.objects.get_or_create(
            name="Terapia par"
        )
        psychodyn, _ = Specialization.objects.get_or_create(
            name="Psychoterapia psychodynamiczna"
        )

        spec_data = [
            {
                "first_name": "Anna",
                "last_name": "Nowak",
                "bio": "Psychoterapeutka CBT z 8-letnim doświadczeniem. Pracuje z osobami dorosłymi doświadczającymi lęku i stresu.",
                "mode": "online",
                "price": 200,
                "specs": [cbt, pary],
            },
            {
                "first_name": "Piotr",
                "last_name": "Wiśniewski",
                "bio": "Psycholog dziecięcy i młodzieżowy. Wspiera rodziców oraz dzieci w trudnościach szkolnych i emocjonalnych.",
                "mode": "stacjonarnie",
                "price": 180,
                "specs": [dzieci],
            },
            {
                "first_name": "Maria",
                "last_name": "Zielińska",
                "bio": "Specjalistka terapii par i rodzin. Pomaga w odbudowie komunikacji i przechodzeniu przez kryzysy w relacji.",
                "mode": "hybrydowo",
                "price": 220,
                "specs": [pary, cbt],
            },
            {
                "first_name": "Ewa",
                "last_name": "Lis",
                "bio": "Psychoterapeutka pracująca w nurcie psychodynamicznym. Prowadzi terapię indywidualną długoterminową.",
                "mode": "stacjonarnie",
                "price": 210,
                "specs": [psychodyn],
            },
        ]

        specialists: list[Specialist] = []
        for item in spec_data:
            specialist, _ = Specialist.objects.update_or_create(
                first_name=item["first_name"],
                last_name=item["last_name"],
                defaults={
                    "bio": item["bio"],
                    "mode": item["mode"],
                    "price": item["price"],
                },
            )
            specialist.specializations.set(item["specs"])
            specialists.append(specialist)

        # Czyścimy wcześniejsze terminy i opinie, aby seed był powtarzalny
        Appointment.objects.all().delete()
        Review.objects.all().delete()

        base_time = timezone.now().replace(
            hour=10, minute=0, second=0, microsecond=0
        ) + timedelta(days=1)

        for idx, specialist in enumerate(specialists):
            Appointment.objects.create(
                specialist=specialist,
                starts_at=base_time + timedelta(days=idx, hours=0),
                status="free",
            )
            Appointment.objects.create(
                specialist=specialist,
                starts_at=base_time + timedelta(days=idx, hours=2),
                status="free",
            )
            Appointment.objects.create(
                specialist=specialist,
                starts_at=base_time + timedelta(days=idx + 1, hours=4),
                status="booked",
                patient_name="Jan Kowalski",
                patient_email="jan.kowalski@example.com",
                notes="Pierwsza konsultacja",
            )

        reviews_data = [
            (specialists[0], "Marta K.", 5, "Bardzo empatyczna atmosfera i konkretne wskazówki już po pierwszym spotkaniu."),
            (specialists[0], "Tomasz W.", 5, "Wygodna forma online, pełen profesjonalizm."),
            (specialists[1], "Karolina P.", 5, "Świetne podejście do dziecka, syn chętnie przychodzi na spotkania."),
            (specialists[2], "Michał i Agnieszka", 4, "Spotkania pomogły nam spokojniej rozmawiać o trudnych tematach."),
            (specialists[3], "Aleksandra N.", 5, "Uważna i zaangażowana terapeutka, polecam."),
        ]
        for specialist, author, rating, comment in reviews_data:
            Review.objects.create(
                specialist=specialist,
                author_name=author,
                rating=rating,
                comment=comment,
            )

        self.stdout.write(
            self.style.SUCCESS(
                f"Gotowe! Załadowano: {Specialization.objects.count()} specjalizacje, "
                f"{Specialist.objects.count()} specjalistów, "
                f"{Appointment.objects.count()} terminów i "
                f"{Review.objects.count()} opinii."
            )
        )
```

> 💡 Użyliśmy `get_or_create` oraz `update_or_create`, dzięki czemu komendę `python manage.py seed` możesz uruchamiać wielokrotnie i nie powstaną duplikaty specjalistów!

Przetestuj komendę:

```bash
python manage.py seed
```

Zapisz pierwszy krok w gicie:

```bash
git add booking/models.py booking/migrations/0002_appointment_review.py booking/management/
git commit -m "Dodaj modele Appointment i Review oraz komendę seed"
```

✅ **Punkt kontrolny 1:** `python manage.py seed` wypisuje `Gotowe! Załadowano: 4 specjalizacje, 4 specjalistów, 12 terminów i 5 opinii.`

---

## Część 2: Dostosowanie panelu administracyjnego `/admin/`

### 2.1. Dlaczego domyślny `/admin/` to za mało?

Na labie 3 zarejestrowaliśmy modele jedną linijką `admin.site.register(Specialist)`.
Daje to podstawowy widok z jedną kolumną tekstu. Gdy w bazie przybywa terminów wizyt i opinii, przyda się:

- tabela z wieloma kolumnami (`list_display`),
- pasek boczny z filtrami (`list_filter`),
- wyszukiwarka tekstowa (`search_fields`),
- wygodny dwukolumnowy wybór specjalizacji (`filter_horizontal`),
- podgląd i edycja terminów oraz opinii **bezpośrednio na karcie specjalisty** (`TabularInline`).

### 2.2. Konfigurujemy `booking/admin.py`

Otwórz plik `booking/admin.py` i zastąp jego zawartość:

```python
from django.contrib import admin

from .models import Appointment, Review, Specialist, Specialization


class AppointmentInline(admin.TabularInline):
    model = Appointment
    extra = 1


class ReviewInline(admin.TabularInline):
    model = Review
    extra = 0


@admin.register(Specialization)
class SpecializationAdmin(admin.ModelAdmin):
    search_fields = ["name"]


@admin.register(Specialist)
class SpecialistAdmin(admin.ModelAdmin):
    list_display = ["first_name", "last_name", "mode", "price"]
    list_filter = ["mode", "specializations"]
    search_fields = ["first_name", "last_name", "bio"]
    filter_horizontal = ["specializations"]
    inlines = [AppointmentInline, ReviewInline]


@admin.register(Appointment)
class AppointmentAdmin(admin.ModelAdmin):
    list_display = ["specialist", "starts_at", "status", "patient_name"]
    list_filter = ["status", "specialist"]
    search_fields = ["patient_name", "patient_email", "specialist__last_name"]


@admin.register(Review)
class ReviewAdmin(admin.ModelAdmin):
    list_display = ["specialist", "author_name", "rating", "created_at"]
    list_filter = ["rating", "specialist"]
    search_fields = ["author_name", "comment"]
```

Co tu się zadziało?

- Dekorator `@admin.register(Specialist)` rejestruje model wraz z klasą konfiguracyjną `SpecialistAdmin`.
- W `AppointmentAdmin` w `search_fields` wpisaliśmy `"specialist__last_name"`: podwójne podkreślenie `__` pozwala szukać terminów również po nazwisku powiązanego specjalisty!
- `AppointmentInline` i `ReviewInline` dziedziczą po `admin.TabularInline` i są podpięte w `inlines = [...]` wewnątrz `SpecialistAdmin`.

### 2.3. Sprawdź nowy panel w przeglądarce

Uruchom `python manage.py runserver` i otwórz **http://127.0.0.1:8000/admin/**:

1. Wejdź w **Appointments**: przefiltruj z prawej strony tylko terminy o statusie *Wolny* albo wpisz w wyszukiwarkę `Nowak`.
2. Wejdź w **Specialists** → kliknij **Anna Nowak**:
   - zobacz nowe okienko wyboru `Specializations` z wyszukiwarką (`filter_horizontal`),
   - przewiń na dół: na tej samej stronie widzisz tabele **Appointments** i **Reviews** Anny Nowak i możesz od razu dopisać nowy wolny termin!

Zatrzymaj serwer (**Ctrl + C**) i zatwierdź zmiany:

```bash
git add booking/admin.py
git commit -m "Dostosuj panel admina (list_display, filtry, wyszukiwarka, inlines)"
```

✅ **Punkt kontrolny 2:** w `/admin/` widać wszystkie 4 modele z kolumnami, filtrami i wyszukiwarką,
a na karcie edycji specjalisty znajdują się tabele jego terminów i opinii.

---

## Część 3: Pierwsze widoki, routing (`urls.py`) i proste szablony HTML

### 3.1. Jak Django obsługuje adres URL?

Do tej pory pod adresem `http://127.0.0.1:8000/` witała nas domyślna rakieta Django, a dane oglądaliśmy tylko jako administrator w `/admin/`.
Czas zrobić strony dla pacjentów!

Gdy użytkownik wpisuje w przeglądarce adres (np. `/specialists/1/`), w Django dzieje się następujący łańcuch:

```text
1. Przeglądarka: GET /specialists/1/
        │
        ▼
2. config/urls.py  ──► przekazuje ruch do ──►  booking/urls.py
                                                      │
                                                      ▼
3. booking/views.py: funkcja specialist_detail(request, pk=1)
   • pobiera dane z bazy przez ORM (Specialist, wolne terminy, opinie)
   • wstawia je do szablonu HTML: booking/templates/booking/specialist_detail.html
        │
        ▼
4. Przeglądarka: wyświetla gotową stronę HTML
```

### 3.2. Piszemy widoki w `booking/views.py`

Widok (*view*) to w najprostszej postaci funkcja Pythona, która przyjmuje obiekt żądania `request` i zwraca odpowiedź `HttpResponse`
(najczęściej wygenerowaną funkcją `render(request, nazwa_szablonu, słownik_z_danymi)`).

Otwórz plik `booking/views.py` i wpisz:

```python
from django.http import HttpRequest, HttpResponse
from django.shortcuts import get_object_or_404, render

from .models import Specialist


def specialist_list(request: HttpRequest) -> HttpResponse:
    specialists = Specialist.objects.prefetch_related("specializations").all()
    return render(
        request,
        "booking/specialist_list.html",
        {"specialists": specialists},
    )


def specialist_detail(request: HttpRequest, pk: int) -> HttpResponse:
    specialist = get_object_or_404(Specialist, pk=pk)
    free_appointments = specialist.appointments.filter(status="free").order_by(
        "starts_at"
    )
    reviews = specialist.reviews.order_by("-created_at")
    return render(
        request,
        "booking/specialist_detail.html",
        {
            "specialist": specialist,
            "free_appointments": free_appointments,
            "reviews": reviews,
        },
    )
```

- `get_object_or_404(Specialist, pk=pk)` pobiera specjalistę o podanym kluczu `pk`, a jeśli taki nie istnieje (np. ktoś wpisze `/specialists/999/`),
  automatycznie zwraca standardową stronę **404 Not Found** zamiast awarii serwera.
- `prefetch_related("specializations")` pobiera od razu specjalizacje wszystkich specjalistów jednym dodatkowym zapytaniem zamiast pytać bazę osobno w każdym obrocie pętli.

### 3.3. Tworzymy proste szablony HTML

Django szuka szablonów w podfolderze `templates/` każdej aplikacji. Żeby szablony różnych aplikacji nie nadpisywały się nawzajem,
stosuje się konwencję `booking/templates/booking/nazwa_pliku.html`.

Utwórz folder `booking/templates/booking/`:

💻 Windows:
```powershell
mkdir booking\templates\booking
```

🍎 macOS:
```bash
mkdir -p booking/templates/booking
```

**1. Szablon listy specjalistów (`booking/templates/booking/specialist_list.html`):**

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <title>Nasi specjaliści | Konsultacje</title>
</head>
<body>
  <h1>Nasi specjaliści</h1>
  <p>Wybierz specjalistę, aby zobaczyć wolne terminy i opinie pacjentów.</p>

  <ul>
    {% for specialist in specialists %}
      <li>
        <a href="{% url 'booking:specialist_detail' specialist.pk %}">
          <strong>{{ specialist.first_name }} {{ specialist.last_name }}</strong>
        </a>
        — {{ specialist.get_mode_display }}, {{ specialist.price }} zł
        <br>
        <small>
          Specjalizacje:
          {% for spec in specialist.specializations.all %}
            {{ spec.name }}{% if not forloop.last %}, {% endif %}
          {% empty %}
            brak
          {% endfor %}
        </small>
      </li>
    {% empty %}
      <li>Brak specjalistów w bazie. Uruchom <code>python manage.py seed</code>.</li>
    {% endfor %}
  </ul>
</body>
</html>
```

**2. Szablon szczegółów specjalisty (`booking/templates/booking/specialist_detail.html`):**

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <title>{{ specialist }} | Konsultacje</title>
</head>
<body>
  <p><a href="{% url 'booking:specialist_list' %}">← Powrót do listy specjalistów</a></p>

  <h1>{{ specialist.first_name }} {{ specialist.last_name }}</h1>
  <p>
    <strong>Forma:</strong> {{ specialist.get_mode_display }} ·
    <strong>Cena konsultacji:</strong> {{ specialist.price }} zł
  </p>

  {% if specialist.bio %}
    <p>{{ specialist.bio }}</p>
  {% endif %}

  <h2>Specjalizacje</h2>
  <ul>
    {% for spec in specialist.specializations.all %}
      <li>{{ spec.name }}</li>
    {% empty %}
      <li>Brak przypisanych specjalizacji.</li>
    {% endfor %}
  </ul>

  <h2>Wolne terminy</h2>
  <ul>
    {% for appointment in free_appointments %}
      <li>{{ appointment.starts_at|date:"Y-m-d H:i" }}</li>
    {% empty %}
      <li>Brak wolnych terminów.</li>
    {% endfor %}
  </ul>

  <h2>Opinie pacjentów</h2>
  <ul>
    {% for review in reviews %}
      <li>
        <strong>{{ review.author_name }}</strong> (ocena: {{ review.rating }}/5):
        {{ review.comment }}
      </li>
    {% empty %}
      <li>Brak opinii.</li>
    {% endfor %}
  </ul>
</body>
</html>
```

W szablonach Django mamy dwa rodzaje znaczników:

- **`{{ zmienna }}`**: wstawia wartość zmiennej (np. `{{ specialist.price }}` lub sformatowaną datę `{{ appointment.starts_at|date:"Y-m-d H:i" }}`),
- **`{% instrukcja %}`**: steruje logiką — pętla `{% for ... %}...{% empty %}...{% endfor %}`, warunek `{% if ... %}...{% endif %}`
  oraz generowanie linków po nazwie ścieżki: `{% url 'booking:specialist_detail' specialist.pk %}`.

> 💡 Na labie 5 rozwiniemy szablony: wydzielimy wspólny nagłówek i nawigację do `base.html`, nadamy im nowoczesny wygląd za pomocą **Tailwind CSS** i dodamy formularz rezerwacji wizyty!

### 3.4. Podłączamy adresy URL (`booking/urls.py` i `config/urls.py`)

Utwórz nowy plik `booking/urls.py`:

```python
from django.urls import path

from . import views

app_name = "booking"

urlpatterns = [
    path("", views.specialist_list, name="specialist_list"),
    path("specialists/<int:pk>/", views.specialist_detail, name="specialist_detail"),
]
```

- `""` to strona główna (`/`),
- `"specialists/<int:pk>/"` przechwytuje liczbę całkowitą z adresu (np. `1` z `/specialists/1/`) i przekazuje ją do funkcji `specialist_detail` jako argument `pk`,
- `app_name = "booking"` i `name="..."` pozwalają używać w szablonach czytelnych nazw `booking:specialist_detail` zamiast wpisywać adresy na sztywno.

Teraz otwórz główny plik `config/urls.py` i dołącz w nim adresy z `booking/urls.py` za pomocą `include`:

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("booking.urls")),
]
```

### 3.5. Testujemy w przeglądarce i wysyłamy na GitHuba

Uruchom `python manage.py runserver` i sprawdź:

1. **http://127.0.0.1:8000/** — zamiast rakiety widzisz listę 4 specjalistów z ich specjalizacjami i cenami!
2. Kliknij **Anna Nowak** — przechodzisz pod adres `http://127.0.0.1:8000/specialists/1/`, widzisz biogram, wolne terminy i opinie pacjentów.
3. Wpisz w pasku adresu **http://127.0.0.1:8000/specialists/999/** — otrzymujesz stronę `Page not found (404)`.

Dopisz w `README.md` w sekcji `## Uruchomienie` wiersz `python manage.py seed` (po `migrate`), zatrzymaj serwer (**Ctrl + C**), zatwierdź zmiany i wyślij na GitHuba:

```bash
git status
git add booking/ config/urls.py README.md
git commit -m "Dodaj widoki, szablony i routing URL dla specjalistów"
git push
```

✅ **Punkt kontrolny 3:** strona główna `/` wyświetla listę specjalistów, kliknięcie otwiera `/specialists/<id>/` z wolnymi terminami i opiniami, a wszystkie zmiany są wypchnięte na GitHuba.

---

## Podsumowanie

- [ ] Rozumiem różnicę między relacją `ManyToManyField` (wiele-do-wielu) a `ForeignKey` (jeden-do-wielu).
- [ ] Dodałem modele `Appointment` i `Review` oraz wykonałem migrację.
- [ ] Mam działającą komendę `python manage.py seed`, która napełnia bazę przykładowymi danymi.
- [ ] Skonfigurowałem `booking/admin.py` (`list_display`, `list_filter`, `search_fields`, `filter_horizontal`, `TabularInline`).
- [ ] Napisałem widoki `specialist_list` i `specialist_detail`, podłączyłem je w `booking/urls.py` i `config/urls.py` oraz utworzyłem pierwsze szablony HTML.

**Zadania po labie:** [zadania.md](zadania.md)

## Typowe problemy

| Objaw | Rozwiązanie |
|---|---|
| `Unknown command: 'seed'` | Sprawdź dokładną ścieżkę i nazwy folderów: `booking/management/commands/seed.py` (w liczbie mnogiej `commands`!) oraz czy w `management/` i `commands/` są pliki `__init__.py`, a klasa w `seed.py` nazywa się dokładnie `Command` |
| `TemplateDoesNotExist at /` (`booking/specialist_list.html`) | Sprawdź, czy szablon leży w podwójnym podfolderze `booking/templates/booking/specialist_list.html` (a nie `booking/templates/specialist_list.html`) |
| `NoReverseMatch at /` | Literówka w `{% url 'booking:specialist_detail' specialist.pk %}` albo brak `app_name = "booking"` w `booking/urls.py` |
| Na liście specjalistów jest pusto | Uruchom `python manage.py seed` |
| `admin.E108: The value of 'list_display[...]' refers to '...', which is not a callable or attribute` | Literówka w nazwie pola w `list_display` w `booking/admin.py` — porównaj z nazwami pól w `booking/models.py` |
