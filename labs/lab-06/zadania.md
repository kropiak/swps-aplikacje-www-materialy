# Lab 6: zadania

---

## Część A: ćwiczenia z labu

### A1. Endpoint opinii: `GET` i `POST /api/specialists/<id>/reviews/`
Dodaj do API możliwość przeglądania i dodawania opinii o wybranym specjaliście:
1. w `booking/serializers.py` utwórz `ReviewSerializer` dla modelu `Review` z polami `["id", "author_name", "rating", "comment", "created_at"]` (`created_at` tylko do odczytu) oraz własną walidacją `validate_rating(self, value)` sprawdzającą przedział `1..5`,
2. w `booking/api_views.py` utwórz widok `SpecialistReviewListCreateAPIView(generics.ListCreateAPIView)`:
   - w `get_queryset()` zwracaj opinie wybranego specjalisty (`Review.objects.filter(specialist_id=self.kwargs["pk"]).order_by("-created_at")`),
   - w `perform_create(self, serializer)` pobierz specjalistę przez `get_object_or_404(Specialist, pk=self.kwargs["pk"])` i zapisz `serializer.save(specialist=specialist)`,
3. zarejestruj ścieżkę `specialists/<int:pk>/reviews/` w `booking/api_urls.py` i przetestuj dodanie opinii (`201 Created`) w Swagger UI (`/api/docs/`).

### A2. Rozbudowa filtrów w `/api/specialists/`: `?q=...` i `?max_price=...`
W `SpecialistListAPIView.get_queryset()` dodaj dwa dodatkowe parametry filtrowania:
1. `?q=...` — wyszukiwanie po nazwisku (`last_name__icontains`),
2. `?max_price=...` — tylko specjaliści o cenie mniejszej lub równej podanej liczbie (`price__lte`, pamiętaj o sprawdzeniu `.isdigit()`),
3. dopisz oba parametry do dekoratora `@extend_schema(parameters=[...])`, aby były widoczne i testowalne w Swagger UI.

### A3. Endpoint odwołania wizyty: `PATCH /api/appointments/<id>/cancel/`
Dodaj endpoint pozwalający odwołać zarezerwowaną wizytę:
1. utwórz widok działający wyłącznie na terminach ze statusem `"booked"` (`queryset = Appointment.objects.filter(status="booked")`),
2. po wywołaniu `PATCH` zmień `status` na `"cancelled"` i zwróć zaktualizowany termin w JSON,
3. przetestuj w Swagger UI, że próba odwołania wolnego terminu zwraca `404 Not Found`.

### A4. Testowanie API z terminala + liczba wolnych terminów (przez PR)
1. Przetestuj swoje API bezpośrednio z terminala (przy uruchomionym `runserver`):
   - 💻 Windows (PowerShell): `Invoke-RestMethod http://127.0.0.1:8000/api/specialists/`
   - 🍎 macOS: `curl -s http://127.0.0.1:8000/api/specialists/ | python3 -m json.tool`
2. W `SpecialistSerializer` dodaj pole wyliczane `free_appointments_count = serializers.SerializerMethodField()` z metodą `get_free_appointments_count(self, obj)`, zwracającą liczbę wolnych terminów danego specjalisty (`obj.appointments.filter(status="free").count()`).
3. Wykonaj zmianę na osobnej gałęzi i scal z `main` przez **Pull Request**.

### A5. ⭐ Trochę poza labem: `ViewSet`, `DefaultRouter` i paginacja
Przeczytaj w [dokumentacji DRF (ViewSets & Routers)](https://www.django-rest-framework.org/api-guide/viewsets/) o klasach `ReadOnlyModelViewSet` oraz `DefaultRouter`, a także o [paginacji](https://www.django-rest-framework.org/api-guide/pagination/).
1. Włącz w `config/settings.py` globalną paginację `PageNumberPagination` z `PAGE_SIZE: 5` i zobacz, jak zmieniła się struktura odpowiedzi JSON (pola `count`, `next`, `previous`, `results`) w `/api/appointments/`.
2. Zastanów się (i sprawdź w Swagger UI), kiedy wygodniejsze są jawne widoki `generics` (jak na labie), a kiedy `ModelViewSet` + `DefaultRouter`.

---

## Część B: Twój projekt

W tej części realizujesz **obszar 4 oceny projektu zaliczeniowego: REST API i dokumentacja Swagger (15 pkt)**:

1. W repozytorium swojego projektu utwórz nową gałąź `rest-api`.
2. Zainstaluj `djangorestframework` i `drf-spectacular`, dopisz oba pakiety do `INSTALLED_APPS` oraz zaktualizuj `requirements.txt`.
3. Skonfiguruj `REST_FRAMEWORK["DEFAULT_SCHEMA_CLASS"]` oraz ścieżki `/api/schema/` i `/api/docs/` (Swagger UI).
4. Utwórz `serializers.py`, `api_views.py` i `api_urls.py` i dodaj **minimum 2 działające endpointy API**:
   - co najmniej 1 endpoint **odczytu** (`GET` — lista/szczegóły głównego zasobu z co najmniej jednym filtrem `?param=...`),
   - co najmniej 1 endpoint **zapisu lub modyfikacji** (`POST` lub `PATCH` z walidacją danych wejściowych).
5. Opisz parametry zapytań przez `@extend_schema`, przetestuj wszystkie endpointy w `/api/docs/`, zaktualizuj `README.md` (dopisz link do `/api/docs/`) i scal gałąź z `main` przez **Pull Request**.
