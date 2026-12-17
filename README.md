# E-commerce Sales & Behavioral Analytics (SQL + Python + Tableau)

Kompleksowa analiza danych sprzedażowych i behawioralnych sklepu internetowego, łącząca eksplorację i weryfikację danych w **Google Colab (SQL / BigQuery + Python)** z wizualizacją w **Tableau**. Obydwa elementy tworzą jeden spójny projekt.

Raport opiera się na zweryfikowanym modelu danych transakcyjnych, w którym rozdzielono poziom sesji od pozycji produktowych i poprawnie wyznaczono kluczowe wskaźniki biznesowe.

---

## Kluczowe wyniki (Executive Summary)

* **Okres analizy:** `2020-11-01` – `2021-01-31`
* **Unikalne sesje:** `349 545`
* **Całkowity przychód (Total Revenue):** `31 971 731,10 USD`
* **Całkowita liczba zamówień (Total Orders):** `33 538`
* **Średnia wartość zamówienia (AOV):** `953,30 USD` *(średnia wartość skumulowanych koszyków per sesja zakupowa)*
* **Wiodący kanał pozyskania ruchu:** **Organic Search** - `35,76%` całkowitego przychodu
* **Lider wśród kategorii produktowych:** **Sofas & armchairs** - `8 388 254,50 USD` przychodu *(wysoki potencjał do cross-sellingu, np. gotowych zestawów salonowych)*

---

## Geografia sprzedaży

### Top 3 kontynenty

| Kontynent | Przychód (USD) | Liczba zamówień |
| :--- | ---: | ---: |
| **Americas** | 17 665 280,00 | 18 553 |
| **Asia** | 7 601 298,30 | 7 950 |
| **Europe** | 5 934 624,20 | 6 261 |

### Top 5 krajów

| Kraj | Przychód (USD) | Liczba zamówień |
| :--- | ---: | ---: |
| **United States** | 13 943 553,90 | 14 673 |
| **India** | 2 809 762,00 | 3 029 |
| **Canada** | 2 437 921,00 | 2 560 |
| **United Kingdom** | 938 317,90 | 1 029 |
| **France** | 710 692,80 | 678 |

---

## Interaktywny dashboard (Tableau)

**[Zobacz interaktywny dashboard w Tableau Public](https://public.tableau.com/app/profile/piotr.nowak8276/viz/shared/TJTHT8JJ4)**

![Dashboard Tableau](images/tableau_dashboard.png)

---

## Model danych i metodologia

Dane pochodzą z publicznego zbioru w **Google BigQuery** (`data-analytics-mate.DA`) i zostały połączone (`LEFT JOIN`) z sześciu tabel:
* `session` - główne informacje o sesjach i dacie (`order_date`, `session_id`)
* `session_params` - geografia, urządzenie, przeglądarka, język i źródło ruchu
* `account_session` oraz `account` - powiązanie z zarejestrowanymi kontami (`registered_user_id`, `is_verified`, `is_unsubscribed`)
* `order` oraz `product` - pozycje zakupowe, kategorie, nazwy i ceny produktów

Wynikowy zbiór zawiera **18 kolumn** (3 numeryczne, 14 kategorycznych, 1 daty/czasu).

**Założenia wyznaczania KPI:**
* **Przychód (`total_revenue`):** suma `price` dla wierszy reprezentujących zrealizowane pozycje produktowe (`df_purchases`, czyli sesje z niepustą wartością `price`).
* **Liczba zamówień (`total_orders`):** `nunique('session_id')` w `df_purchases` - każda zrealizowana sesja zakupowa odpowiada jednemu zamówieniu, dzięki czemu koszyki wieloproduktowe nie zawyżają liczby transakcji.
* **Braki danych:** zidentyfikowano i opisano naturalne braki wynikające z `LEFT JOIN` (m.in. niezalogowani goście, sesje bez zakupu).

---

## Narzędzia i technologie

* **Baza danych i zapytania:** Google BigQuery (SQL)
* **Analiza i wizualizacja w Pythonie:** Google Colab, `google-cloud-bigquery`, `pandas`, `matplotlib`, `seaborn`
* **BI i dashboarding:** Tableau

---

## Struktura repozytorium

* `notebook/Portfolio_Project_1_2.ipynb` - pełny notatnik z zapytaniem SQL, analizą braków danych, wyliczeniem KPI oraz wizualizacjami
* `images/tableau_dashboard.png` - podgląd dashboardu Tableau
