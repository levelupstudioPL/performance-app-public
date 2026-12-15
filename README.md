# Perfo Daily — pobieranie

Codzienna shortlista poprawek kampanii Google Ads dla zespołów performance x-kom / Neonet.
To repozytorium zawiera **tylko pliki instalacyjne** (kod aplikacji jest w prywatnym repozytorium).

## Pobierz najnowszą wersję

Zakładka **Releases** → najnowsze wydanie:

| System | Plik | Uwagi |
|---|---|---|
| Windows 10/11 | `PerfoDaily-Setup-<wersja>.exe` | Serwer + aplikacja (typ „Serwer + aplikacja” u prowadzącego, „Tylko aplikacja” u specjalistów). SmartScreen: *Więcej informacji → Uruchom mimo to*. |
| macOS Apple Silicon (M1–M4) | `PerfoDaily-<wersja>-mac-arm64.dmg` | Przeciągnij obie aplikacje do Applications; pierwsze uruchomienie: *prawy klik → Otwórz*. |
| macOS Intel | `PerfoDaily-<wersja>-mac-x64.dmg` | jw. |

Pliki `PerfoDailyApp-*`, `latest.yml`, `latest-mac.yml` służą automatycznej aktualizacji aplikacji — nie pobieraj ich ręcznie.

## Po instalacji

1. Serwer otwiera przeglądarkę z kreatorem konta administratora (tylko u prowadzącego).
2. Aplikacja desktopowa: ikona w zasobniku / pasku menu; na komputerze serwera łączy się sama, na innych wpisz adres serwera od prowadzącego.
3. Aplikacja aktualizuje się sama (Windows); na macOS pokazuje powiadomienie o nowej wersji z linkiem.

Dane serwera: `%LOCALAPPDATA%\PerfoDaily` (Windows) / `~/Library/Application Support/PerfoDaily` (macOS).
