# Wydatki Tracker

Ta aplikacja umożliwia wprowadzenie, przeglądanie, grupowanie, filtrowanie i analizowanie danych wydatków za pomocą plików CSV.

## 📄 Specyfikacja pliku wejściowego CSV

Plik CSV musi mieć następującą strukturę kolumn, bez nagłówków (pierwszy wiersz musi być nagłówkiem w wygenerowanym pliku `sample_wydatki.csv`):

| Kolumna | Nazwa (Header) | Opis | Format oczekiwany | Przykładowe dane |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Data | Data poniesienia wydatku. | Rok-Miesiąc-Dzień (YYYY-MM-DD) | 2026-10-25 |
| 2 | Kategoria | Kategoria wydatku (np. Jedzenie, Transport). | Tekst | Jedzenie |
| 3 | Opis | Krótki opis transakcji. | Tekst | Obiad w kawiarni |
| 4 | Kwota | Kwotowa wartość wydatku. | Liczba z dwoma miejscami dziesiętnymi. | 45.50 |
| 5 | Waluta | Waluta użyta dla kwoty. | Kod waluty (np. PLN, EUR). | PLN |

**Uwagi:**
*   Kwota i data muszą być prawidłowo sformatowane.
*   W przypadku plików z wieloma walutami, aplikacja będzie wyświetlać sumę według waluty.

## 🚀 Użycie

1.  Otwórz `wydatki.html` w przeglądarce.
2.  Kliknij przycisk "Wczytaj CSV" i wybierz swój plik wydatków.
3.  Aplikacja automatycznie wyświetli i przeanalizuje dane.

## 📂 Przykładowe dane

Przykładowe dane są dostępne w pliku [sample_wydatki.csv](./sample_wydatki.csv).