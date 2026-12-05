# Jakub Dzwoniarski

Profil, który widzisz to cmentarz pomysłów biznesowych. Najczęściej z marketingu lub sprzedaży, bo to z nich się wywodzę. 


Portfolio tutaj skupia się na rozwiązaniach IT i decyzjach architektonicznych w oprogramowaniu a NIE na perfekcji w kodzie.


UWAGA: Dużo jest tutaj ubitych pomysłów na których się uczyłem. Możesz trafić na slop z AI, zanim programowałem manualnie.


Zapraszam. 


**JavaScript / TypeScript · Node.js · Python · GO**

**[Otwórz interaktywne demo portalu →](https://dzwoniar.github.io/portal-projektowy-demo/)** Zmień status zadania, przełącz widok klienta i sprawdź symulację powiadomienia. Bez konta i konfiguracji.

## Wybrane projekty

| Projekt | Co rozwiązuje | Co sprawdzić |
| --- | --- | --- |
| [Astoka](https://github.com/dzwoniar/astoka) | Materiał wideo → projekt, transkrypcja i propozycje highlightów (MVP) | Next.js 16, FastAPI, Celery i PostgreSQL; kontrakty API, zadania asynchroniczne i testy Python |
| [Portal Projektowy Demo](https://github.com/dzwoniar/portal-projektowy-demo) | Wspólny plan pracy klienta i zespołu: zadania, komentarze, KPI i outbox | Adapter danych w pamięci, ograniczenia widoków, bezpieczne renderowanie DOM; 6 testów |
| [Faktury Cashflow](https://github.com/dzwoniar/faktury-cashflow)<br>[Otwórz dashboard](https://dzwoniar.github.io/faktury-cashflow/) | Faktury i płatności CSV → rozrachunki, prognoza przepływów i dashboard HTML | Kwoty w groszach, daty, częściowe płatności, deterministyczność; 61 testów |
| [Raport Kliencki PL](https://github.com/dzwoniar/raport-kliencki-pl)<br>[Otwórz raport](https://dzwoniar.github.io/raport-kliencki-pl/) | Meta Ads CSV i feedback klienta → KPI oraz raport decyzyjny HTML | Walidacja lejka, źródła danych i jawne N/A; 14 testów |

Każde z tych repozytoriów ma instrukcję uruchomienia, mapę kodu i CI. Dane demonstracyjne są syntetyczne, a zakres MVP i wymagania środowiska opisuje README każdego projektu.

## Więcej kodu

- [Lead Magnet Express](https://github.com/dzwoniar/lead-magnet-express) — brief JSON + SVG → landing; opcjonalny Worker MailerLite, walidacja formularza i testy integracji na atrapach.
- [AI Tech Tutor](https://github.com/dzwoniar/ai-tech-tutor) — lokalny transkrypt JSONL → instrukcja Markdown/HTML; parser, cykl sesji i testy offline.
- [Mój Mały Wszechświat](https://github.com/dzwoniar/my-max-universe) i [Asteroids](https://github.com/dzwoniar/Asteroids-MANUAL-Game) — gry w Canvas 2D oraz Pythonie/Pygame.

<details>
<summary>O repozytorium profilu i wcześniejszym landing page</summary>

To repozytorium wyświetla README profilu i zachowuje wcześniejszy prototyp „Darmowy Audyt Marketingu” w [index.html](index.html). HTML, CSS i JavaScript są w jednym pliku, a fonty pochodzą z Google Fonts. Formularz tylko waliduje dane i zmienia widok; nie ma odbiornika zgłoszeń.

```sh
git clone https://github.com/dzwoniar/dzwoniar.git
cd dzwoniar
python -m http.server 8000 --bind 127.0.0.1
```

Podgląd: [http://127.0.0.1:8000](http://127.0.0.1:8000). Używaj danych testowych.

</details>
