# Perfo Daily

**Codzienny asystent specjalisty performance.** Łączy dane z Google Analytics 4 i Google Ads dla kont x-kom i Neonet i każdego ranka wystawia krótką listę zadań: co dziś poprawić w kampaniach, dlaczego i jak. Zamiast przeglądać panele, specjalista dostaje gotową shortlistę najważniejszych problemów, odhacza wykonane poprawki, a aplikacja po kilku dniach sama sprawdza, czy zmiana przyniosła efekt.

To repozytorium zawiera **pliki instalacyjne** (kod aplikacji jest w prywatnym repozytorium).

---

## Co robi aplikacja

**1. Zbiera dane** — z Google Ads (kampanie, grupy reklam, słowa kluczowe, wyszukiwane hasła, produkty) i GA4 (sesje, konwersje, przychód, landingi, urządzenia). Źródło: API Google po zalogowaniu kontem Google albo eksporty CSV.

**2. Analizuje je zestawem reguł** — ok. 30 reguł w siedmiu obszarach:

| Obszar | Przykład problemu, który wykrywa |
|---|---|
| **Koszt** | kampania pali budżet poniżej progu rentowności, CPA 2× nad celem, hasła bez konwersji od 30 dni |
| **Strategia** | strategia stawek bez wystarczającej liczby konwersji, budżet ograniczony przy dobrym ROAS, brand miesza się z generykiem |
| **Treść** | słaba siła reklamy RSA, brak rozszerzeń, nagłówki bez słowa kluczowego |
| **Słowa kluczowe** | kanibalizacja między kampaniami, brak wykluczeń dla haseł śmieciowych |
| **Landing** | strona z wysokim odrzuceniem lub bez ruchu w GA4 mimo kosztu w Ads |
| **Feed** | produkty z kosztem bez wyświetleń w sklepie |
| **Tracking** | rozjazd konwersji Ads vs GA4, kampania bez dopasowania w GA4 |

Każde wykrycie dostaje wynik `wartość × pewność × pilność × nowość`. Na listę trafia maksymalnie 10 najważniejszych kart dziennie (plus wszystkie krytyczne), z limitem na obszar, żeby lista nie była samymi „kosztami”. Problemy nadrzędne wyciszają pochodne — np. zepsuty tracking blokuje alerty o CPA, bo liczby i tak są niewiarygodne.

**3. Pokazuje shortlistę** — każda karta to: co się dzieje (z liczbami), dlaczego to ważne, konkretny krok do wykonania, link do obiektu w Google Ads. Specjalista oznacza *Zrobione*, *Odkładam* albo *Nie dotyczy* (z powodem).

**4. Weryfikuje efekt** — po 7 dniach od oznaczenia „Zrobione” aplikacja porównuje metryki przed/po i zapisuje wynik: poprawa, bez zmian, pogorszenie. Widok *Status* pokazuje, co zespół zrobił i co z tego wyszło.

**5. Warstwa Claude (opcjonalnie)** — po wpisaniu klucza Anthropic API karty dostają przycisk: zaproponuj nagłówki RSA, wygeneruj listę wykluczeń, wyjaśnij problem prościej, zadaj pytanie o tę kartę. Dane są oczyszczane z e-maili i telefonów przed wysłaniem.

## Jak to działa technicznie

- **Serwer** (Python, lokalna baza SQLite) stoi na komputerze prowadzącego zespół: pobiera dane, liczy reguły, trzyma konta i historię. Codziennie o 7:00 uruchamia pełny cykl: synchronizacja → analiza → weryfikacja.
- **Aplikacja desktopowa** (ikona w zasobniku / pasku menu) u każdego specjalisty: pokazuje listę dnia, liczbę otwartych kart na ikonie, pozwala odhaczać zadania.
- **Bezpieczeństwo**: lokalne konta z hasłem (min. 12 znaków), role *specjalista / lead / admin*, dostęp do kont reklamowych per użytkownik, blokada po 5 nieudanych logowaniach, dziennik zdarzeń. Dane nie opuszczają firmy — poza zapytaniami do API Google i (jeśli włączone) Anthropic.
- **Aktualizacje**: aplikacja sama sprawdza nowe wersje w tym repozytorium.

---

## Pobierz najnowszą wersję

<!-- DOWNLOADS:START — ten blok podmienia automatycznie workflow publikacji; nie edytuj ręcznie -->
**Aktualna wersja: 0.4.0** (wszystkie wydania: [Releases](https://github.com/levelupstudioPL/performance-app-public/releases))

| System | Pobierz | Uwagi |
|---|---|---|
| Windows 10/11 | [PerfoDaily-Setup-0.4.0.exe](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.4.0/PerfoDaily-Setup-0.4.0.exe) | Serwer + aplikacja (typ „Serwer + aplikacja” u prowadzącego, „Tylko aplikacja” u specjalistów). SmartScreen: *Więcej informacji → Uruchom mimo to*. |
| macOS Apple Silicon (M1–M4) | [PerfoDaily-0.4.0-mac-arm64.dmg](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.4.0/PerfoDaily-0.4.0-mac-arm64.dmg) | Przeciągnij obie aplikacje do Applications; pierwsze uruchomienie: *prawy klik → Otwórz*. |
| macOS Intel | [PerfoDaily-0.4.0-mac-x64.dmg](https://github.com/levelupstudioPL/performance-app-public/releases/download/perfo-v0.4.0/PerfoDaily-0.4.0-mac-x64.dmg) | jw. |
<!-- DOWNLOADS:END -->

Pliki `PerfoDailyApp-*`, `latest.yml`, `latest-mac.yml` służą automatycznej aktualizacji aplikacji — nie pobieraj ich ręcznie.

## Po instalacji

1. Serwer otwiera przeglądarkę z kreatorem konta administratora (tylko u prowadzącego).
2. Admin w zakładce **Dane** łączy konto Google (Analytics + Ads), pobiera dane z API lub wgrywa CSV i klika *Przelicz* — pojawia się pierwsza lista.
3. Admin zakłada konta specjalistom i przypisuje im konta reklamowe (x-kom / Neonet).
4. Aplikacja desktopowa: na komputerze serwera łączy się sama, na innych wpisz adres serwera od prowadzącego.
5. Aplikacja aktualizuje się sama (Windows); na macOS pokazuje powiadomienie o nowej wersji z linkiem.

Dane serwera: `%LOCALAPPDATA%\PerfoDaily` (Windows) / `~/Library/Application Support/PerfoDaily` (macOS).

## Typowy dzień specjalisty

1. Rano ikona w zasobniku pokazuje np. „6” — sześć kart na dziś.
2. Otwiera listę: karty posortowane od najważniejszej, z gotowym krokiem do wykonania.
3. Wykonuje poprawki w Google Ads, odhacza *Zrobione*; to, co nie ma sensu — *Nie dotyczy* z powodem (uczy to aplikację, żeby nie wracała z tym samym).
4. Po tygodniu w widoku *Status* widzi, które poprawki zadziałały.
