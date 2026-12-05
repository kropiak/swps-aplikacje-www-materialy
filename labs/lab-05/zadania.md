# Lab 5: zadania

---

## Część A: ćwiczenia z labu

### A1. Wyszukiwarka specjalistów po nazwisku lub opisie (`/?q=...`)
Na stronie głównej (`specialist_list.html`) dodaj prostą wyszukiwarkę tekstową:
1. nad siatką specjalistów umieść formularz `<form method="get">` z polem `<input type="text" name="q" value="{{ search_query }}" placeholder="Szukaj po nazwisku...">` i przyciskiem *Szukaj*,
2. w `specialist_list` w `booking/views.py` odczytaj `search_query = request.GET.get("q", "").strip()` i jeśli nie jest pusty, przefiltruj specjalistów: `specialists = specialists.filter(last_name__icontains=search_query)`,
3. przekaż `search_query` do szablonu, aby wpisana fraza nie znikała z pola po kliknięciu *Szukaj*.

### A2. Średnia ocena na karcie specjalisty
W widoku `specialist_detail` (lub na liście specjalistów) oblicz średnią ocenę specjalisty za pomocą `Avg`:
1. zaimportuj `from django.db.models import Avg`,
2. w `specialist_detail` policz `avg_rating = reviews.aggregate(avg=Avg("rating"))["avg"]`,
3. przekaż `avg_rating` do szablonu `specialist_detail.html` i wyświetl w nagłówku karty specjalisty odznakę ze średnią oceną (np. `★ {{ avg_rating|floatformat:1 }} / 5`, a gdy brak opinii: `Brak ocen`).

### A3. Własna walidacja imienia i nazwiska w `BookingForm`
W klasie `BookingForm` w `booking/forms.py` dopisz metodę `clean_patient_name(self)`:
1. pobierz wartość `name = self.cleaned_data["patient_name"].strip()`,
2. sprawdź, czy zawiera przynajmniej jedną spację (`" " not in name`) lub jest krótsza niż 5 znaków — jeśli tak, zgłoś wyjątek `raise forms.ValidationError("Podaj pełne imię i nazwisko (oddzielone spacją).")`,
3. zwróć oczyszczoną wartość `return name` i przetestuj walidację w przeglądarce, wpisując samo imię `Jan`.

### A4. Podstrona „Sprawdź swoje rezerwacje” po adresie e-mail (przez PR)
Zanim na labie 7 wprowadzimy logowanie użytkowników, dodaj prostą podstronę `/my-appointments/`, na której pacjent po wpisaniu swojego adresu e-mail w polu `GET` (`?email=...`) może sprawdzić swoje nadchodzące zarezerwowane wizyty (`Appointment.objects.filter(patient_email__iexact=email, status="booked")`).
Dodaj link *Moje wizyty* w pasku nawigacji w `base.html`. Wykonaj zadanie na osobnej gałęzi i scal z `main` przez **Pull Request**.

### A5. ⭐ Trochę poza labem: walidacja kilku pól jednocześnie (`clean()`) i blokada przeszłych terminów
Przeczytaj w [dokumentacji walidacji formularzy Django 6.0](https://docs.djangoproject.com/pl/6.0/ref/forms/validation/) o różnicy między metodą `clean_<pole>()` a ogólną metodą `clean(self)`.
Następnie:
1. w `ReviewForm` w metodzie `clean(self)` sprawdź: jeśli ocena `rating` jest niska (`<= 2`), a pole `comment` jest puste, zgłoś błąd wymagający uzasadnienia niskiej oceny komentarzem,
2. w `specialist_detail` oraz `book_appointment` upewnij się, że za pomocą `timezone.now()` pokazywane i rezerwowane są wyłącznie terminy z przyszłości (`starts_at__gt=timezone.now()`).

---

## Część B: Twój projekt

W tej części domykasz **warstwę webową** swojego projektu zaliczeniowego (komplet wymagań do obszaru **3. Warstwa webowa: widoki, szablony, formularze – 25 pkt**):

1. W repozytorium swojego projektu utwórz nową gałąź `szablony-i-formularze`.
2. Utwórz szablon bazowy `base.html` z podłączonym Tailwind CSS (lub innym arkuszem stylów), wspólną nawigacją oraz sekcją wyświetlającą powiadomienia `{% if messages %}`.
3. Przebuduj szablony listy i szczegółów z labu 4 tak, aby dziedziczyły po `base.html` (`{% extends %}`) i miały estetyczny, czytelny układ (karty, tabele, odznaki).
4. Utwórz plik `forms.py` i dodaj **minimum 1 działający formularz `ModelForm`** z walidacją, który zapisuje lub aktualizuje dane w bazie (np. dodanie recenzji lub wypożyczenie gry, zapis na wydarzenie, dodanie sesji treningowej, zgłoszenie adopcji):
   - formularz musi używać metody `POST` i zawierać `{% csrf_token %}`,
   - po poprawnym zapisie widok powinien dodać komunikat `messages.success(...)` i wykonać `redirect(...)`,
   - przy błędnych danych formularz powinien wyświetlić komunikaty błędów przy polach.
5. Zaktualizuj `README.md`, wyślij gałąź na GitHuba i scal ją z `main` przez **Pull Request**.
