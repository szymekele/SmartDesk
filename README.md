# SmartDesk

Inteligentny pulpit ucznia i desktopowe narzędzie wspomagające organizację nauki, zarządzanie zadaniami oraz prowadzenie notatek, zrealizowane w technologii C# .NET Framework (Windows Forms) z lokalną bazą Microsoft SQL Server LocalDB (`SmartDesk_DB.mdf`).

## Spis treści

- [Informacje ogólne](#informacje-ogólne)
- [Cel i zakres funkcjonalny](#cel-i-zakres-funkcjonalny)
- [Architektura i baza danych](#architektura-i-baza-danych)
- [Kluczowe mechanizmy techniczne](#kluczowe-mechanizmy-techniczne)
- [Struktura repozytorium](#struktura-repozytorium)
- [Kompilacja i uruchomienie](#kompilacja-i-uruchomienie)
- [Instrukcja obsługi](#instrukcja-obsługi)
- [Diagnostyka i rozwiązywanie problemów](#diagnostyka-i-rozwiązywanie-problemów)

## Informacje ogólne

- **Nazwa projektu**: Inteligentny pulpit ucznia (SmartDesk)
- **Autor**: Szymon Elendt
- **Platforma docelowa**: .NET Framework / Windows Forms (Windows 10 / Windows 11 64-bit)
- **Język programowania**: C#
- **Baza danych**: Microsoft SQL Server Express LocalDB (`(LocalDB)\MSSQLLocalDB`)
- **Licencja**: MIT

## Cel i zakres funkcjonalny

Celem aplikacji jest zapewnienie uczniom i studentom lekkiego, scentralizowanego środowiska desktopowego do codziennej organizacji nauki, zastępującego rozproszone pliki tekstowe i tradycyjne notatniki.

### Główne moduły

- **Panel zadań (To-Do List)**: Dodawanie (z walidacją minimum 3 znaków), edycja oraz usuwanie bieżących zadań.
- **Archiwum zadań ukończonych**: Automatyczne przenoszenie odznaczonych pozycji do historii (`TasksCompleted`) oraz zliczanie ukończonych zadań.
- **Moduł nauki i notatek (`Topics & Notes`)**: Tworzenie tematów, edycja notatek, podgląd wybranej notatki w dedykowanym oknie modalnym oraz eksport całej bazy wiedzy do pliku `.txt` (UTF-8).
- **Panel statystyk i czasu**: Wbudowany minutnik (`Timer`) zliczający czas pracy z aplikacją i zapisujący go w bazie w formacie godzinowym (`HH:mm`).
- **Personalizacja interfejsu**: Przełączanie pomiędzy motywem jasnym a ciemnym (Dark Theme).

## Architektura i baza danych

Aplikacja została oparta na architekturze warstwowej w ramach formularza głównego `Form1.cs`:

- **Warstwa prezentacji (UI)**: Główny pulpit (`Form1.cs`, `Form1.Designer.cs`) oraz dynamiczne okna podglądu notatek z obsługą podwójnego buforowania.
- **Warstwa logiki biznesowej**: Obsługa asynchronicznych powiadomień UI (`Task.Delay`), ochrona przed zapętlaniem zdarzeń `ItemCheck` oraz odświeżanie list.
- **Warstwa dostępu do danych (DAL)**: Komunikacja z plikiem `SmartDesk_DB.mdf` przez ADO.NET (`SqlConnection`, `SqlCommand`, `SqlDataAdapter`) oraz typowany zestaw danych `SmartDesk_DBDS.xsd`.

### Struktura tabel (`SmartDesk_DB.mdf`)

- **`Tasks`** (`Id`, `content`) — aktywne zadania do wykonania.
- **`TasksCompleted`** (`Id`, `content`) — historia ukończonych zadań.
- **`Topics`** (`Id`, `Name`, `Note`) — tematy nauki oraz przypisane do nich notatki.
- **`AppTime`** (`Id`, `TotalMinutes`) — łączny czas spędzony z uruchomioną aplikacją.

## Kluczowe mechanizmy techniczne

- **Pełna obsługa polskich znaków (Unicode)**: Wykorzystanie typu `NVARCHAR` z sortowaniem `COLLATE Polish_CI_AS`, parametrów `SqlDbType.NVarChar` oraz kodowania `UTF-8` podczas eksportu notatek.
- **Blokada rekurencji zdarzeń (`isUpdatingCheckState`)**: Flaga zabezpieczająca `CheckedListBox` przed niezamierzonym wywoływaniem zdarzenia `ItemCheck` podczas programowego ładowania lub odznaczania elementów.
- **Precyzyjna detekcja kliknięcia checkboxa**: Analiza współrzędnych kursora (`PointToClient`, `GetItemRectangle`) rozdziela kliknięcie w tekst zadania (wybór do edycji) od kliknięcia w sam checkbox (oznaczenie zadania jako ukończonego).
- **Asynchroniczne potwierdzenie zapisu**: Tymczasowa zmiana stanu przycisku zapisu notatki na **„ZAPISANO!”** z wykorzystaniem `await Task.Delay(1500)` bez blokowania wątku interfejsu.

## Struktura repozytorium

```text
SmartDesk/
├── SmartDesk.slnx                  # Plik rozwiązania Visual Studio
├── SmartDesk.csproj                # Plik projektu C# Windows Forms
├── App.config                      # Konfiguracja połączenia z bazą danych
├── Program.cs                      # Punkt wejścia aplikacji
├── Form1.cs                        # Logika biznesowa, obsługa zdarzeń i zapytań SQL
├── Form1.Designer.cs               # Definicja kontrolek i układu formularza
├── Form1.resx                      # Zasoby formularza
├── SmartDesk_DB.mdf                # Lokalna baza danych MS SQL Server LocalDB
├── SmartDesk_DB_log.ldf            # Dziennik transakcji bazy danych
├── SmartDesk_DBDS.xsd              # Schemat typowanego zestawu danych
└── Properties/                     # Właściwości i zasoby zestawu
```

## Kompilacja i uruchomienie

### Wymagania wstępne

- System **Windows 10** lub **Windows 11** (64-bit, ok. 30 MB wolnego miejsca)
- **Visual Studio 2019 / 2022** z pakietem *.NET desktop development*
- **SQL Server Express LocalDB** (`(LocalDB)\MSSQLLocalDB`)

### Kroki uruchomienia

1. Pobierz lub sklonuj repozytorium projektu.
2. Otwórz plik rozwiązania `SmartDesk.slnx` (lub `SmartDesk.csproj`) w programie **Visual Studio**.
3. W oknie **Solution Explorer** wybierz plik `SmartDesk_DB.mdf` i upewnij się, że właściwość **Copy to Output Directory** jest ustawiona na **Copy if newer**.
4. Skompiluj projekt skrótem `Ctrl + Shift + B` i uruchom aplikację klawiszem `F5`.

## Instrukcja obsługi

1. **Zarządzanie zadaniami**: Wpisz treść zadania (min. 3 znaki) i kliknij **DODAJ ZADANIE**. Kliknij tekst zadania na liście, aby wczytać je do edycji (**EDYTUJ**), lub zaznacz bezpośrednio kwadracik checkboxa, aby przenieść je do ukończonych. Zaznaczone pozycje można trwale skasować przyciskiem **USUŃ**.
2. **Nauka i notatki**: Dodaj nowy temat przyciskiem **DODAJ TEMAT**, wybierz go z listy rozwijanej, uzupełnij treść notatki i kliknij **ZAPISZ**. Przycisk **WYŚWIETL** otwiera pełny podgląd w osobnym oknie, a **EKSPORTUJ NOTATKI** zapisuje wszystkie tematy i notatki do pliku `.txt`.
3. **Statystyki i motyw**: Panel **STATYSTYKI** aktualizuje czas nauki co minutę i pokazuje liczbę wykonanych zadań. Przycisk **ZMIEŃ MOTYW** w prawym górnym rogu przełącza tryb jasny i ciemny.

## Diagnostyka i rozwiązywanie problemów

| Objaw / Komunikat | Możliwa przyczyna | Rozwiązanie |
| :--- | :--- | :--- |
| Polskie znaki zamieniają się w `?` | Kolumny w bazie mają typ `VARCHAR` zamiast `NVARCHAR` | Zmień typ kolumn w bazie na `NVARCHAR(MAX)` z `COLLATE Polish_CI_AS`. |
| Dane znikają po restarcie aplikacji | Właściwość pliku `SmartDesk_DB.mdf` ustawiona na *Copy always* | Zmień **Copy to Output Directory** pliku `.mdf` na **Copy if newer**. |
| Błąd blokady pliku bazy przy starcie | Plik `.mdf` jest otwarty w *SQL Server Object Explorer* | Zamknij podgląd tabel w Visual Studio i uruchom aplikację ponownie. |
