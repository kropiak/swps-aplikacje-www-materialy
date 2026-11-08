# Lab 4: zadania

---

## Część A: ćwiczenia z labu

### A1. Rozbudowa komendy `seed`
W pliku `booking/management/commands/seed.py`:
1. dopisz piątego specjalistę (np. *Marek Dąbrowski*, tryb `online`, cena `190` zł) i przypisz mu dwie specjalizacje,
2. dodaj do `reviews_data` dwie nowe opinie,
3. uruchom `python manage.py seed` dwukrotnie pod rząd i sprawdź w `/admin/` lub na stronie głównej, że w bazie jest dokładnie **5 specjalistów** (bez duplikatów).

### A2. Własna kolumna obliczeniowa w `SpecialistAdmin`
W `booking/admin.py` możesz dodać do `list_display` nie tylko nazwy pól modelu, ale też własną metodę liczącą wartość w locie:
1. wewnątrz `SpecialistAdmin` dopisz metodę zwracającą liczbę wolnych terminów danego specjalisty:

   ```python
   @admin.display(description="Wolne terminy")
   def free_appointments_count(self, obj: Specialist) -> int:
       return obj.appointments.filter(status="free").count()
   ```

2. dopisz `"free_appointments_count"` do `list_display` w `SpecialistAdmin` i sprawdź efekt w `/admin/booking/specialist/`.

### A3. Trzeci widok: lista specjalizacji (`/specializations/`)
Dodaj w aplikacji nową stronę wyświetlającą wszystkie specjalizacje wraz z liczbą przypisanych do nich specjalistów:
1. w `booking/views.py` napisz funkcję `specialization_list(request)`, która pobiera `Specialization.objects.prefetch_related("specialists").all()` i renderuje szablon `booking/specialization_list.html`,
2. utwórz szablon `booking/templates/booking/specialization_list.html` wypisujący nazwę każdej specjalizacji i imiona oraz nazwiska przypisanych do niej specjalistów (z linkami do ich profili),
3. podepnij widok w `booking/urls.py` pod ścieżką `path("specializations/", views.specialization_list, name="specialization_list")` i dodaj link nawigacyjny na stronie głównej.

### A4. Filtrowanie listy specjalistów przez parametr GET (`/?mode=online`)
Na stronie głównej chcemy pozwolić pacjentowi filtrować specjalistów po formie pracy (`online`, `stacjonarnie`, `hybrydowo`):
1. w `specialist_list` w `booking/views.py` odczytaj parametr z paska adresu: `selected_mode = request.GET.get("mode")`,
2. jeśli `selected_mode` należy do `("online", "stacjonarnie", "hybrydowo")`, przefiltruj QuerySet: `specialists = specialists.filter(mode=selected_mode)`,
3. w `specialist_list.html` dodaj nad listą pasek linków:
   `<a href="/">Wszyscy</a> | <a href="/?mode=online">Online</a> | <a href="/?mode=stacjonarnie">Stacjonarnie</a> | <a href="/?mode=hybrydowo">Hybrydowo</a>`.
4. wykonaj to zadanie na osobnej gałęzi `filtr-trybu-pracy`, wyślij na GitHuba i scal przez **Pull Request**.

### A5. ⭐ Trochę poza labem: walidatory pól (`MinValueValidator`, `MaxValueValidator`) i `list_editable`
W modelu `Review` pole `rating` ma reprezentować ocenę w skali 1–5, ale samo `PositiveSmallIntegerField()` pozwala wpisać np. `99`.
Przeczytaj w [dokumentacji walidatorów Django 6.0](https://docs.djangoproject.com/pl/6.0/ref/validators/), jak użyć `MinValueValidator(1)` oraz `MaxValueValidator(5)` na polu `rating`:

```python
from django.core.validators import MaxValueValidator, MinValueValidator

rating = models.PositiveSmallIntegerField(
    validators=[MinValueValidator(1), MaxValueValidator(5)]
)
```

Dodaj walidatory, utwórz migrację i spróbuj w `/admin/` wystawić ocenę `10`.
Sprawdź też w dokumentacji Django Admin opcję `list_editable = ["price", "mode"]` w `SpecialistAdmin`, która pozwala zmieniać ceny specjalistów bezpośrednio w tabeli zbiorczej!

---

## Część B: Twój projekt

W tej części domykasz pełny model danych i panel admina w swoim projekcie zaliczeniowym (komplet wymagań do obszaru **2. Model domeny i panel admina – 25 pkt**) oraz tworzysz pierwsze widoki (start obszaru **3. Warstwa webowa – 25 pkt**):

1. W repozytorium swojego projektu utwórz nową gałąź `model-domeny-i-widoki`.
2. Rozbuduj `models.py` o pozostałe modele z opisu projektu tak, aby mieć łącznie **minimum 4 powiązane ze sobą modele** (używające relacji `ForeignKey` i/lub `ManyToManyField`) z sensownymi metodami `__str__`. Wykonaj `makemigrations` i `migrate`.
3. *(Bardzo zalecane)* Napisz własną komendę `python manage.py seed` w `<twoja_aplikacja>/management/commands/seed.py`, która tworzy po kilka przykładowych obiektów każdego modelu.
4. Skonfiguruj `admin.py` używając klas `ModelAdmin` (`@admin.register`):
   - ustaw czytelne kolumny `list_display` dla głównych modeli,
   - dodaj `list_filter` oraz `search_fields`,
   - dodaj przynajmniej jeden widok podrzędny `TabularInline` (np. recenzje lub wypożyczenia na karcie gry, wizyty na karcie zwierzęcia, ćwiczenia w planie treningowym).
5. Utwórz `urls.py` w swojej aplikacji, podepnij go przez `include()` w `config/urls.py` i przygotuj **2 pierwsze widoki z prostymi szablonami HTML**:
   - widok listy głównych obiektów pod adresem `/`,
   - widok szczegółów pojedynczego obiektu pod adresem `/<obiekt>/<int:pk>/` (wykorzystujący `get_object_or_404` i wyświetlający też obiekty powiązane relacją).
6. Zaktualizuj `README.md`, wyślij gałąź na GitHuba i scal ją z `main` przez **Pull Request**.
