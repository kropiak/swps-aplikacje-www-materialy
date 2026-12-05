# Projektowanie aplikacji webowych – materiały do laboratoriów

**SWPS, Psychologia i informatyka, rok 2, semestr zimowy 2026/2027**
Prowadzący: dr inż. Krzysztof Ropiak

Tutaj znajdziesz instrukcje do laboratoriów, zadania, ściągawki i slajdy.
Kod aplikacji, którą piszemy razem na zajęciach, jest w osobnym repozytorium:
👉 [kropiak/swps-aplikacje-www-labs](https://github.com/kropiak/swps-aplikacje-www-labs)

Slajdy w wersji online: 👉 [kropiak.github.io/swps-aplikacje-www-materialy](https://kropiak.github.io/swps-aplikacje-www-materialy/)
Animacje przepływu żądania (Lab 4–6): 👉 [request-flow.html](https://kropiak.github.io/swps-aplikacje-www-materialy/animations/request-flow.html)

---

## Co budujemy?

Przez cały semestr rozwijamy jedną aplikację: **system rezerwacji konsultacji psychologicznych**.
Pacjent może przejrzeć listę specjalistów, sprawdzić wolne terminy, zarezerwować wizytę i wystawić opinię.
Wszystkie dane są fikcyjne.

Równolegle tworzysz **własny projekt** na wybrany temat. Po każdym labie dodajesz do niego podobną funkcjonalność
(część B zadań).

## Plan zajęć

| # | Forma | Temat | Instrukcja | Zadania | Slajdy | Kod po labie |
|---|---|---|---|---|---|---|
| 1 | online | Środowisko pracy: terminal, Python, venv, pip, VS Code, git | [instrukcja](labs/lab-01/README.md) | [zadania](labs/lab-01/zadania.md) | [slajdy](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-01.html) | [`lab-01`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-01) |
| 2 | online | Git i GitHub: terminal i VS Code | [instrukcja](labs/lab-02/README.md) | [zadania](labs/lab-02/zadania.md) | [slajdy](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-02.html) | [`lab-02`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-02) |
| 3 | online | Start z Django: projekt, aplikacja, modele, ORM, admin | [instrukcja](labs/lab-03/README.md) | [zadania](labs/lab-03/zadania.md) | [slajdy](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-03.html) | [`lab-03`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-03) |
| 4 | online | Model domeny, panel admina, widoki, routing | [instrukcja](labs/lab-04/README.md) | [zadania](labs/lab-04/zadania.md) | [slajdy](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-04.html) | [`lab-04`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-04) |
| 5 (wprowadzenie) | materiał | Wprowadzenie do CSS i Tailwind CSS | [instrukcja](labs/lab-05-css-and-tailwind/README.md) | [zadania](labs/lab-05-css-and-tailwind/zadania.md) | – | – |
| 5 | online | HTML, CSS (Tailwind), szablony Django, formularz | [instrukcja](labs/lab-05/README.md) | [zadania](labs/lab-05/zadania.md) | [slajdy](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-05.html) | [`lab-05`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-05) |
| 6 | online | REST API: Django REST Framework, OpenAPI, Swagger | [instrukcja](labs/lab-06/README.md) | [zadania](labs/lab-06/zadania.md) | [slajdy](https://kropiak.github.io/swps-aplikacje-www-materialy/slides/lab-06.html) | [`lab-06`](https://github.com/kropiak/swps-aplikacje-www-labs/tree/lab-06) |
| 7 | online | Użytkownicy i bezpieczeństwo: logowanie, tokeny, uprawnienia | wkrótce | | | `lab-07` |
| 8 | pracownia | Konsultacje projektów, pomoc przy błędach | – | – | – | – |
| 9 | pracownia | Prezentacje projektów | – | – | – | – |

## Ściągawki

- [Terminal: PowerShell (Windows) i zsh (macOS)](sciagawki/terminal.md)
- [Python: venv i pip](sciagawki/venv-pip.md)
- [Git](sciagawki/git.md)
- [Django: polecenia `manage.py`](sciagawki/django.md)

## Jak korzystać z repozytorium z kodem?

Repozytorium [`swps-aplikacje-www-labs`](https://github.com/kropiak/swps-aplikacje-www-labs) ma osobną gałąź dla każdego labu.
Gałąź `lab-04` zawiera kod w takim stanie, w jakim był **na koniec** labu 4.

Aplikację piszesz **we własnym repozytorium**. Repozytorium kursowe służy do porównania kodu albo skopiowania brakujących plików,
gdy coś nie działa lub opuściłeś zajęcia:

- na GitHubie wybierz gałąź (przycisk z nazwą gałęzi nad listą plików) i przeglądaj pliki,
- albo pobierz całą gałąź: **Code → Download ZIP**,
- albo w terminalu: `git clone -b lab-04 https://github.com/kropiak/swps-aplikacje-www-labs.git lab-04`.

> Masz problem z instalacją na swoim komputerze? W repozytorium z kodem jest konfiguracja **GitHub Codespaces**.
> Kliknij **Code → Codespaces → Create codespace** i pracuj w przeglądarce. Instrukcja jest w README tamtego repozytorium.

---

## Kryteria oceny projektu zaliczeniowego (51–100 pkt)

Zgodnie z sylabusem, do zaliczenia przedmiotu wymagane jest uzyskanie min. **51 pkt na 100 pkt**. Punktacja jest tak skonstruowana, aby student systematycznie wykonujący **Część B** po Lab 1–7 miał gotowy projekt na 90–100 pkt:

| Obszar | Kryteria szczegółowe | Punkty | Odpowiada Części B z: |
|---|---|---:|---|
| **1. Repozytorium, Git i dokumentacja** | Sensowna historia commitów (nie jeden commit na końcu), poprawny `.gitignore` (brak `.venv` i `db.sqlite3` w repo), użycie min. 1 gałęzi i Pull Requesta, czytelny `README.md` (opis, instrukcja uruchomienia). | **15 pkt** | Lab 1 – Lab 2 |
| **2. Model domeny i panel admina** | Min. 4 powiązane modele Django (`ForeignKey` / `ManyToManyField`) dopasowane do tematu, działające migracje, skonfigurowany panel `/admin/` (`list_display`, filtry lub wyszukiwarka). | **25 pkt** | Lab 3 – Lab 4 |
| **3. Warstwa webowa (widoki, szablony, formularze)** | Estetyczny interfejs oparty na dziedziczeniu szablonów (`base.html`), widok listy i szczegółów obiektu, min. 1 działający formularz z walidacją zapisujący dane do bazy. | **25 pkt** | Lab 4 – Lab 5 |
| **4. REST API i dokumentacja Swagger** | Działające endpointy DRF (odczyt listy/szczegółów oraz zapis/modyfikacja) wraz z interaktywną dokumentacją OpenAPI (`/api/docs/`). | **15 pkt** | Lab 6 |
| **5. Użytkownicy, uprawnienia i prezentacja kodu** | Obsługa logowania, rozróżnienie uprawnień (gość vs zalogowany użytkownik) oraz samodzielne omówienie kodu i uzasadnienie przyjętych rozwiązań na Lab 9. | **20 pkt** | Lab 7 + Lab 9 |
| **RAZEM** | Progi ocen: **3.0** od 51 pkt · **3.5** od 61 pkt · **4.0** od 71 pkt · **4.5** od 81 pkt · **5.0** od 91 pkt | **100 pkt** | |

---

## Literatura

- [Oficjalna dokumentacja Django](https://docs.djangoproject.com/pl/)
- [Dokumentacja Django REST Framework](https://www.django-rest-framework.org/)
- Antonio Melé, *Django 5. Praktyczne tworzenie aplikacji internetowych w Pythonie*, Helion 2025
