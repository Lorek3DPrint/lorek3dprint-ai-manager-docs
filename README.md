# Lorek3DPrint AI Manager

Wewnętrzna aplikacja firmy Lorek3DPrint wspomagająca zarządzanie
sprzedażą produktów wykonywanych technologią druku 3D.

## Aktualna wersja
0.1.0 — wersja rozwojowa.

## Aktualny zakres
- Lokalny panel demonstracyjny w języku polskim.
- Logowanie właściciela i sesje serwerowe.
- Integracja OAuth 2.0 z PKCE dla Allegro Sandbox.
- Sprawdzanie połączenia i podstawowych informacji o koncie.
- Bezpieczne przechowywanie i odświeżanie tokenów.

Integracja jest sprawdzona w testach offline.
Rzeczywiste połączenie z Allegro Sandbox jest w trakcie konfiguracji.
Aplikacja nie wykonuje obecnie operacji na produkcyjnym Allegro.

## Wykorzystywane uprawnienie
allegro:api:profile:read — sprawdzenie konta połączonego z aplikacją.

## Bezpieczeństwo
Dane dostępowe i tokeny pozostają w lokalnym magazynie aplikacji.
To repozytorium zawiera wyłącznie publiczną dokumentację.
