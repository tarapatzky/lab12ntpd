# Raport z Laboratorium 12: Business Intelligence - Metabase

## Zadanie 1: Przygotowanie środowiska
Środowisko zostało uruchomione lokalnie przy wykorzystaniu narzędzia Docker Compose. W tym celu zdefiniowano plik `docker-compose.yml` zawierający dwa serwisy:
- Hurtownię danych analitycznych: obraz **postgres:16**.
- Narzędzie Business Intelligence: obraz **metabase/metabase:latest**.

Uruchomienie środowiska odbyło się za pomocą komendy z poziomu terminala:
`docker compose up -d`

## Zadanie 2: Załadowanie danych do bazy analitycznej
Dane wejściowe dotyczące transakcji zostały przygotowane w pliku `data/transactions.csv` i załadowane do bazy PostgreSQL przy użyciu skryptu napisanego w języku Python. 

Połączenie narzędzia Metabase z bazą zrealizowano z następującymi parametrami:
- **Typ bazy:** PostgreSQL
- **Host:** postgres
- **Port:** 5432
- **Nazwa bazy:** ntpd
- **Użytkownik / Hasło:** bi / bi

![Widok tabeli w Metabase](screen1_tabela.png)

## Zadanie 3 i 4: Pytania, Wykresy i Dashboard
W narzędziu Metabase utworzono trzy bazowe zapytania (Questions):
1. **Pytanie z kreatora wizualnego (Tabela):** Idealnie nadaje się do szybkiego przeglądu szczegółowych, surowych rekordów w bazie.
2. **Pytanie z agregacją (Wykres kołowy):** Najlepiej obrazuje strukturę i udział procentowy poszczególnych kategorii w całkowitym przychodzie.
3. **Pytanie SQL (Wykres słupkowy):** Ułatwia czytanie długich nazw kategorii i pozwala na błyskawiczne wizualne porównanie zysków.

Utworzono interaktywny dashboard zawierający powyższe wykresy oraz globalny filtr czasu (Date Range) aktualizujący wszystkie powiązane karty. Dodano również analizę trendu sprzedaży w czasie (wykres liniowy).

![Dashboard Metabase](screen2_dashboard.png)

## Zadanie 5: Wskaźniki i wnioski
Zdefiniowano dwa główne wskaźniki (KPI) umieszczone na szczycie dashboardu:
- **Total Revenue (Łączny przychód):** Suma wartości wszystkich opłaconych transakcji.
- **Average Order Value (Średnia wartość zamówienia):** Średnia kwota koszyka.

### Pytania biznesowe i udostępnianie
Kategoria *Electronics* generuje największy przychód w badanym okresie. Wyniki można udostępniać zespołowi poprzez generowanie publicznego linku, eksport do CSV lub ustawienie automatycznej subskrypcji mailowej.

### Odpowiedzi na pytania z instrukcji:
- **Przetwarzanie danych a warstwa BI:** Przetwarzanie to praca inżynierska (ETL "pod maską"), natomiast BI to wizualna warstwa prezentacji dla użytkownika biznesowego.
- **Dashboard a raport statyczny:** Dashboard jest interaktywny (można klikać i filtrować dane "na żywo"), podczas gdy raport to zamknięty plik (np. PDF) z wynikami z danego momentu.
- **Zapytanie ad-hoc a KPI:** Ad-hoc to jednorazowa odpowiedź na konkretne, nagłe pytanie, a KPI to stały wskaźnik zdrowia firmy monitorowany codziennie.
- **Metabase vs inne narzędzia:** Metabase jest szybki do wdrożenia i łatwy dla nietechnicznych osób. Apache Superset lepiej radzi sobie z gigantycznymi danymi Big Data (ale jest trudniejszy), a Power BI to potężny korporacyjny standard, lecz wymaga licencji i ekosystemu Microsoft.