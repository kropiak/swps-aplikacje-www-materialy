# Lab 6: REST API (Django REST Framework), OpenAPI i Swagger UI

**Cel:** po tych zajęciach aplikacja `konsultacje` — obok dotychczasowych stron HTML dla ludzi — udostępnia **REST API w formacie JSON**
oparte na **Django REST Framework (DRF)** oraz automatycznie generowaną, interaktywną dokumentację **OpenAPI / Swagger UI (`/api/docs/`)**.

**Kod po labie:** gałąź [`lab-06`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-06)
**Slajdy:** [lab-06](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-06.html)
**Animacja przepływu żądania:** [REST API: JSON i PATCH](https://kropiak.github.io/swps-aplikacje-www-materialy/animations/request-flow.html?scene=lab6)
**Ściągawki:** [django](../../sciagawki/django.md) · [git](../../sciagawki/git.md)

| Część | Czas | Temat |
|---|---|---|
| 1 | 45 min | Czym jest REST API i JSON; instalacja DRF, serializery i endpointy `/api/specialists/` |
| 2 | 45 min | Endpoint `/api/appointments/`, filtrowanie i rezerwacja wizyty przez `PATCH` |
| 3 | 45 min | Dokumentacja OpenAPI (`drf-spectacular`) i testowanie w Swagger UI (`/api/docs/`) |

**Wymagania:** ukończony [lab 5](../lab-05/README.md): działające szablony, formularze i baza danych z danymi testowymi (`python manage.py seed`).

> 📌 **Zanim zaczniesz:** otwórz folder `konsultacje` w VS Code, upewnij się, że w terminalu widzisz **`(.venv)`**,
> a serwer `python manage.py runserver` uruchamia się bez błędów.

---

## Część 1: REST API, JSON i pierwsze endpointy w DRF

### 1.1. Po co aplikacji REST API, skoro ma już strony HTML?

Dotąd nasze widoki Django zwracały **kod HTML** (przeznaczony do wyświetlenia człowiekowi w przeglądarce).
A co, jeśli z tej samej bazy danych ma korzystać:
- aplikacja mobilna (iOS / Android),
- osobny frontend w JavaScript (React / Vue),
- inny system (np. kalendarz lub skrypt w Pythonie)?

Dla innych programów HTML jest niewygodny. Zamiast tego serwer wystawia **REST API**, które przesyła czyste dane w formacie **JSON**:

```json
{
  "id": 1,
  "first_name": "Anna",
  "last_name": "Nowak",
  "mode": "online",
  "price": 180
}
```

Cztery podstawowe zasady REST API w pigułce:

| Element | Przykład | Znaczenie |
|---|---|---|
| **Zasób (URL)** | `/api/specialists/`, `/api/appointments/1/` | rzeczownik określający dane |
| **Metoda HTTP** | `GET`, `POST`, `PATCH`, `DELETE` | akcja: odczyt, utworzenie, częściowa zmiana, usunięcie |
| **Format danych** | `application/json` | ustrukturyzowany tekst (obiekty `{}` i listy `[]`) |
| **Kod odpowiedzi** | `200 OK`, `201 Created`, `400 Bad Request`, `404 Not Found` | wynik operacji zrozumiały dla klienta |

### 1.2. Instalacja Django REST Framework (`djangorestframework`)

Zainstaluj bibliotekę DRF w aktywnym `.venv` i zaktualizuj `requirements.txt`:

```bash
pip install djangorestframework
pip freeze > requirements.txt
```

Następnie dopisz `'rest_framework'` do `INSTALLED_APPS` w pliku `config/settings.py`:

```python
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'rest_framework',
    'booking',
]
```

### 1.3. Serializery (`booking/serializers.py`)

**Serializer** w DRF to odpowiednik `ModelForm` dla świata JSON — tłumaczy obiekty modeli Django na JSON (przy odczycie) oraz waliduje przychodzący JSON i zapisuje go do bazy (przy zapisie).

Utwórz nowy plik `booking/serializers.py`:

```python
from rest_framework import serializers

from .models import Specialist, Specialization


class SpecializationSerializer(serializers.ModelSerializer):
    class Meta:
        model = Specialization
        fields = ["id", "name"]


class SpecialistSerializer(serializers.ModelSerializer):
    mode_display = serializers.CharField(source="get_mode_display", read_only=True)
    specializations = SpecializationSerializer(many=True, read_only=True)

    class Meta:
        model = Specialist
        fields = [
            "id",
            "first_name",
            "last_name",
            "bio",
            "mode",
            "mode_display",
            "price",
            "specializations",
        ]
```

> 💡 Zauważ zagnieżdżone pole `specializations = SpecializationSerializer(many=True, read_only=True)`:
> dzięki niemu zamiast samych numerów `[1, 3]` w odpowiedzi JSON zobaczymy czytelne obiekty `[{"id": 1, "name": "Terapia poznawczo-behawioralna"}]`!

### 1.4. Pierwsze widoki i trasy API (`booking/api_views.py`, `booking/api_urls.py`)

Aby nie mieszać widoków HTML z widokami JSON, umieścimy kod API w osobnych plikach `booking/api_views.py` oraz `booking/api_urls.py`.

**1. Utwórz `booking/api_views.py`:**

```python
from rest_framework import generics

from .models import Specialist
from .serializers import SpecialistSerializer


class SpecialistListAPIView(generics.ListAPIView):
    serializer_class = SpecialistSerializer

    def get_queryset(self):
        queryset = Specialist.objects.prefetch_related("specializations").all()
        mode = self.request.query_params.get("mode")
        if mode in {"online", "stacjonarnie", "hybrydowo"}:
            queryset = queryset.filter(mode=mode)
        return queryset


class SpecialistDetailAPIView(generics.RetrieveAPIView):
    queryset = Specialist.objects.prefetch_related("specializations").all()
    serializer_class = SpecialistSerializer
```

**2. Utwórz `booking/api_urls.py`:**

```python
from django.urls import path

from . import api_views

urlpatterns = [
    path(
        "specialists/",
        api_views.SpecialistListAPIView.as_view(),
        name="api_specialist_list",
    ),
    path(
        "specialists/<int:pk>/",
        api_views.SpecialistDetailAPIView.as_view(),
        name="api_specialist_detail",
    ),
]
```

**3. Podłącz trasy `/api/` w `config/urls.py`:**

```python
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("booking.urls")),
    path("api/", include("booking.api_urls")),
]
```

Uruchom `python manage.py runserver` i otwórz w przeglądarce:
- **http://127.0.0.1:8000/api/specialists/** (zobaczysz wbudowany interfejs *Browsable API* DRF!),
- **http://127.0.0.1:8000/api/specialists/?mode=online**,
- **http://127.0.0.1:8000/api/specialists/1/**,
- **http://127.0.0.1:8000/api/specialists/?format=json** (surowy JSON).

Zapisz krok w gicie:

```bash
git add requirements.txt config/settings.py config/urls.py booking/serializers.py booking/api_views.py booking/api_urls.py
git commit -m "Zainstaluj DRF i dodaj endpointy listy oraz szczegółów specjalistów"
```

✅ **Punkt kontrolny 1:** adres `/api/specialists/` zwraca listę specjalistów w JSON wraz ze specjalizacjami, filtr `?mode=online` zawęża wyniki, a `/api/specialists/1/` zwraca pojedynczego specjalistę.

---

## Część 2: Terminy wizyt, filtrowanie i rezerwacja przez `PATCH`

### 2.1. Dwa serializery dla `Appointment` — bezpieczeństwo i wygoda

W przypadku terminów wizyt (`Appointment`) potrzebujemy dwóch różnych „widoków” na ten sam model:
1. **`AppointmentSerializer`** (do odczytu listy terminów) — pokazuje termin, specjalistę i status, ale **świadomie pomija `patient_email`**, aby nie ujawniać publicznie adresów e-mail pacjentów!
2. **`AppointmentBookSerializer`** (do rezerwacji wolnego terminu przez `PATCH`) — przyjmuje od klienta `patient_name`, `patient_email` i opcjonalnie `notes`, a pola `id`, `specialist`, `starts_at` i `status` traktuje jako tylko do odczytu (`read_only_fields`).

Dopisz oba serializery na końcu `booking/serializers.py` (pamiętaj o dopisaniu `Appointment` do importu modeli na górze pliku):

```python
from rest_framework import serializers

from .models import Appointment, Specialist, Specialization

# ... SpecializationSerializer i SpecialistSerializer bez zmian ...


class AppointmentSerializer(serializers.ModelSerializer):
    specialist_name = serializers.StringRelatedField(source="specialist", read_only=True)
    status_display = serializers.CharField(source="get_status_display", read_only=True)

    class Meta:
        model = Appointment
        fields = [
            "id",
            "specialist",
            "specialist_name",
            "starts_at",
            "status",
            "status_display",
            "patient_name",
            "notes",
        ]


class AppointmentBookSerializer(serializers.ModelSerializer):
    patient_name = serializers.CharField(max_length=100, required=True, allow_blank=False)
    patient_email = serializers.EmailField(required=True, allow_blank=False)
    notes = serializers.CharField(required=False, allow_blank=True, default="")

    class Meta:
        model = Appointment
        fields = [
            "id",
            "specialist",
            "starts_at",
            "status",
            "patient_name",
            "patient_email",
            "notes",
        ]
        read_only_fields = ["id", "specialist", "starts_at", "status"]

    def validate(self, attrs):
        if not attrs.get("patient_name"):
            raise serializers.ValidationError(
                {"patient_name": "Podaj imię i nazwisko pacjenta."}
            )
        if not attrs.get("patient_email"):
            raise serializers.ValidationError(
                {"patient_email": "Podaj adres e-mail pacjenta."}
            )
        return attrs
```

> 💡 **Dlaczego sprawdzamy `patient_name` i `patient_email` również w metodzie `validate()`?**
> Metoda HTTP `PATCH` oznacza *częściową* aktualizację (`partial=True`), więc DRF domyślnie pozwala pominąć pola z `required=True`.
> Dodatkowy warunek w `validate()` gwarantuje, że wysłanie pustego `{}` zwróci błąd **`400 Bad Request`**, zamiast zarezerwować wizytę bez danych pacjenta!

### 2.2. Widoki terminów i rezerwacji (`booking/api_views.py` i `booking/api_urls.py`)

Rozbuduj `booking/api_views.py` o dwa nowe widoki:
- `AppointmentListAPIView` — lista terminów z filtrowaniem po `?status=free|booked|cancelled` oraz `?specialist=<id>`,
- `AppointmentBookAPIView` — rezerwacja przez `PATCH /api/appointments/<id>/book/`.

```python
from rest_framework import generics

from .models import Appointment, Specialist
from .serializers import (
    AppointmentBookSerializer,
    AppointmentSerializer,
    SpecialistSerializer,
)

# ... SpecialistListAPIView i SpecialistDetailAPIView bez zmian ...


class AppointmentListAPIView(generics.ListAPIView):
    serializer_class = AppointmentSerializer

    def get_queryset(self):
        queryset = Appointment.objects.select_related("specialist").order_by("starts_at")
        status = self.request.query_params.get("status")
        if status in {"free", "booked", "cancelled"}:
            queryset = queryset.filter(status=status)

        specialist_id = self.request.query_params.get("specialist")
        if specialist_id and specialist_id.isdigit():
            queryset = queryset.filter(specialist_id=int(specialist_id))

        return queryset


class AppointmentBookAPIView(generics.UpdateAPIView):
    queryset = Appointment.objects.filter(status="free")
    serializer_class = AppointmentBookSerializer
    http_method_names = ["patch"]

    def perform_update(self, serializer):
        serializer.save(status="booked")
```

Zwróć uwagę na dwie bardzo ważne linijki w `AppointmentBookAPIView`:
1. `queryset = Appointment.objects.filter(status="free")` — jeśli ktoś spróbuje drugi raz zarezerwować ten sam termin (który ma już status `"booked"`), Django nie znajdzie go w tym `queryset` i zwróci **`404 Not Found`**. To prosta ochrona przed podwójną rezerwacją!
2. `perform_update` wymusza `status="booked"` po stronie serwera — klient nie może sam przesłać dowolnego statusu.

Dopisz nowe ścieżki do `booking/api_urls.py`:

```python
from django.urls import path

from . import api_views

urlpatterns = [
    path(
        "specialists/",
        api_views.SpecialistListAPIView.as_view(),
        name="api_specialist_list",
    ),
    path(
        "specialists/<int:pk>/",
        api_views.SpecialistDetailAPIView.as_view(),
        name="api_specialist_detail",
    ),
    path(
        "appointments/",
        api_views.AppointmentListAPIView.as_view(),
        name="api_appointment_list",
    ),
    path(
        "appointments/<int:pk>/book/",
        api_views.AppointmentBookAPIView.as_view(),
        name="api_appointment_book",
    ),
]
```

### 2.3. Przetestuj filtrowanie i rezerwację w Browsable API

1. Otwórz **http://127.0.0.1:8000/api/appointments/?status=free** i zanotuj `id` dowolnego wolnego terminu (np. `1`).
2. Otwórz **http://127.0.0.1:8000/api/appointments/1/book/** (zastąp `1` swoim wolnym `id`).
3. Na dole strony w formularzu *PATCH* wpisz dane pacjenta i kliknij **PATCH**:
   - odpowiedź ma kod **`200 OK`** oraz `"status": "booked"`,
   - odśwież stronę lub kliknij **PATCH** jeszcze raz — tym razem dostaniesz **`404 Not Found`**, bo termin nie jest już wolny!

Zapisz krok w gicie:

```bash
git add booking/serializers.py booking/api_views.py booking/api_urls.py
git commit -m "Dodaj endpoint terminów z filtrowaniem i rezerwację przez PATCH"
```

✅ **Punkt kontrolny 2:** `/api/appointments/?status=free&specialist=1` zwraca wolne terminy wybranego specjalisty bez pola `patient_email`, a `PATCH /api/appointments/<id>/book/` zmienia status na `booked` i blokuje powtórną rezerwację.

---

## Część 3: Dokumentacja OpenAPI (`drf-spectacular`) i Swagger UI

### 3.1. Czym jest OpenAPI i Swagger UI?

Gdy budujesz API, inni programiści (lub Twój własny frontend) muszą wiedzieć, jakie adresy istnieją, jakie parametry przyjmują i co zwracają.
Zamiast pisać dokumentację ręcznie w Wordzie czy Markdownie (gdzie szybko się dezaktualizuje), korzystamy ze standardu **OpenAPI**:
- biblioteka **`drf-spectacular`** automatycznie analizuje Twoje widoki i serializery DRF, generując plik schematu `/api/schema/`,
- **Swagger UI** pod adresem `/api/docs/` zamienia ten schemat w piękną, **interaktywną stronę**, z której możesz od razu wysyłać prawdziwe żądania (*Try it out*).

### 3.2. Instalacja i konfiguracja `drf-spectacular`

Zainstaluj pakiet i zaktualizuj `requirements.txt`:

```bash
pip install drf-spectacular
pip freeze > requirements.txt
```

W `config/settings.py`:
1. dopisz `'drf_spectacular'` do `INSTALLED_APPS` (pod `'rest_framework'`),
2. na końcu pliku dodaj konfigurację DRF i metadane dokumentacji:

```python
REST_FRAMEWORK = {
    'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema',
}

SPECTACULAR_SETTINGS = {
    'TITLE': 'Konsultacje psychologiczne API',
    'DESCRIPTION': 'REST API systemu rezerwacji konsultacji psychologicznych (SWPS).',
    'VERSION': '1.0.0',
}
```

Następnie dodaj w `config/urls.py` dwa nowe adresy: `/api/schema/` oraz `/api/docs/`:

```python
from django.contrib import admin
from django.urls import include, path
from drf_spectacular.views import SpectacularAPIView, SpectacularSwaggerView

urlpatterns = [
    path("admin/", admin.site.urls),
    path("", include("booking.urls")),
    path("api/", include("booking.api_urls")),
    path("api/schema/", SpectacularAPIView.as_view(), name="schema"),
    path(
        "api/docs/",
        SpectacularSwaggerView.as_view(url_name="schema"),
        name="swagger-ui",
    ),
]
```

### 3.3. Opis parametrów zapytań za pomocą `@extend_schema`

`drf-spectacular` sam rozpozna pola z serializerów, ale nie zgadnie naszych ręcznych filtrów z `query_params` (`?mode=...`, `?status=...`, `?specialist=...`).
Dodajmy dekoratory `@extend_schema` w `booking/api_views.py`, dzięki czemu w Swagger UI pojawią się gotowe listy rozwijane dla tych filtrów:

```python
from drf_spectacular.utils import OpenApiParameter, extend_schema
from rest_framework import generics

from .models import Appointment, Specialist
from .serializers import (
    AppointmentBookSerializer,
    AppointmentSerializer,
    SpecialistSerializer,
)


@extend_schema(
    summary="Lista specjalistów",
    parameters=[
        OpenApiParameter(
            name="mode",
            type=str,
            enum=["online", "stacjonarnie", "hybrydowo"],
            description="Opcjonalny filtr trybu pracy specjalisty.",
        ),
    ],
)
class SpecialistListAPIView(generics.ListAPIView):
    # ... bez zmian ...
```

Analogicznie oznacz pozostałe trzy klasy w `booking/api_views.py`:
- `SpecialistDetailAPIView`: `@extend_schema(summary="Szczegóły specjalisty")`
- `AppointmentListAPIView`:
  ```python
  @extend_schema(
      summary="Lista terminów wizyt",
      parameters=[
          OpenApiParameter(
              name="status",
              type=str,
              enum=["free", "booked", "cancelled"],
              description="Filtr po statusie terminu.",
          ),
          OpenApiParameter(
              name="specialist",
              type=int,
              description="Filtr po ID specjalisty.",
          ),
      ],
  )
  ```
- `AppointmentBookAPIView`: `@extend_schema(summary="Rezerwacja wolnego terminu")`

### 3.4. Link do Swagger UI w nawigacji i testowanie *Try it out*

W pliku `booking/templates/booking/base.html` dodaj w pasku `<nav>` link do dokumentacji API:

```html
        <a href="/api/docs/" class="text-slate-600 hover:text-indigo-700">
          API (Swagger)
        </a>
```

Teraz uruchom serwer (`python manage.py runserver`) i przetestuj dokumentację:
1. Otwórz **http://127.0.0.1:8000/api/docs/** (lub kliknij **API (Swagger)** w górnym pasku aplikacji).
2. Rozwiń **`GET /api/specialists/`**, kliknij **Try it out**, wybierz `mode = online` i kliknij **Execute** — na dole zobaczysz odpowiedź JSON, kod `200` oraz gotowe polecenie `curl`.
3. Rozwiń **`GET /api/appointments/`**, wybierz `status = free` i znajdź `id` wolnego terminu.
4. Rozwiń **`PATCH /api/appointments/{id}/book/`**, kliknij **Try it out**, wpisz `id` oraz JSON z `patient_name` i `patient_email`, a następnie kliknij **Execute**.
5. Przejdź na stronę główną HTML **http://127.0.0.1:8000/** — zarezerwowany przez API termin od razu zniknął z listy wolnych terminów, bo obie warstwy (HTML i REST API) korzystają z tej samej bazy danych!

Zatrzymaj serwer (**Ctrl + C**), zatwierdź zmiany i wyślij na GitHuba:

```bash
git add requirements.txt config/settings.py config/urls.py booking/api_views.py booking/templates/booking/base.html
git commit -m "Skonfiguruj OpenAPI i Swagger UI (drf-spectacular)"
git push
```

✅ **Punkt kontrolny 3:** pod adresem `/api/docs/` działa interaktywny Swagger UI ze wszystkimi 4 endpointami i filtrami, a rezerwacja wykonana przez Swaggera zapisuje się w bazie danych.

---

## Podsumowanie

- [ ] Rozumiem różnicę między widokiem HTML a REST API (JSON, metody HTTP `GET`/`POST`/`PATCH`/`DELETE`, kody `200`/`400`/`404`).
- [ ] Zainstalowałem `djangorestframework` i zdefiniowałem serializery w `booking/serializers.py` (z zagnieżdżonymi specjalizacjami i bez ujawniania `patient_email` na publicznej liście).
- [ ] Wystawiłem endpointy `/api/specialists/`, `/api/specialists/<id>/`, `/api/appointments/` z filtrami oraz rezerwację `PATCH /api/appointments/<id>/book/`.
- [ ] Skonfigurowałem `drf-spectacular`, opisałem parametry za pomocą `@extend_schema` i przetestowałem API w Swagger UI (`/api/docs/`).

**Zadania po labie:** [zadania.md](zadania.md)

## Typowe problemy

| Objaw | Rozwiązanie |
|---|---|
| `ModuleNotFoundError: No module named 'rest_framework'` lub `'drf_spectacular'` | Aktywuj `.venv` i zainstaluj brakujący pakiet: `pip install djangorestframework drf-spectacular` |
| `AttributeError` albo brak schematu na `/api/docs/` | Sprawdź, czy w `config/settings.py` masz ustawione `REST_FRAMEWORK = {'DEFAULT_SCHEMA_CLASS': 'drf_spectacular.openapi.AutoSchema'}` oraz oba pakiety w `INSTALLED_APPS` |
| `405 Method Not Allowed` na `/api/appointments/1/book/` | Ten endpoint akceptuje wyłącznie metodę **`PATCH`** (nie `GET` ani `POST`) |
| `404 Not Found` przy rezerwacji przez `PATCH` | Wybrany termin ma już status `booked` lub `cancelled` — sprawdź wolne terminy przez `GET /api/appointments/?status=free` |
| `400 Bad Request` z komunikatem o polach przy `PATCH` | Sprawdź poprawność JSON-a (podwójne cudzysłowy `"..."`, poprawny format e-maila oraz oba wymagane pola `patient_name` i `patient_email`) |
