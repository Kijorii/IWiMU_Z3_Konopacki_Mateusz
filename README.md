# System doradczy wyboru systemu RPG

System ekspertowy oparty na bazie reguł, wspomagający wybór systemu gier fabularnych (RPG) na podstawie preferencji graczy (klimat, średni wiek grupy, złożoność mechaniki oraz nastawienie na walkę). Projekt realizowany w ramach przedmiotu **Inżynieria wiedzy i maszynowe uczenie** (Wydział Informatyki UKW, Kamień milowy A / Zadanie Z3).

## Struktura repozytorium

* `app.py` – interfejs webowy w technologii Streamlit generujący formularz na podstawie pliku JSON, wyświetlający rekomendację, opis „co to?”, wyjaśnienie „jak?” oraz raport weryfikacji bazy.
* `se/silnik.py` – silnik wnioskujący (wnioskowanie w przód i wstecz) wraz z modułem wyjaśnień (`opisz_regule`, `wyjasnij_jak`, `coto`, obsługa pytania `?` w konsoli).
* `se/weryfikacja.py` – automatyczny weryfikator spójności bazy wiedzy (odpowiednik programu Cake).
* `se/sprawdz_format.py` – walidator składni i struktury pliku JSON.
* `se/test_silnik.py` – testy jednostkowe silnika na bazie referencyjnej `kawa.json`.
* `se/test_moja_dziedzina.py` – testy przypadków dla własnej bazy wiedzy.
* `wiedza/moja_dziedzina.json` – własna baza wiedzy (20 reguł, 3 poziomy wnioskowania).
* `wiedza/kawa.json` oraz `wiedza/kawa_z_bledami.json` – bazy referencyjne do testów weryfikatora.

## Uruchomienie projektu

### 1. Przygotowanie środowiska (Linux / `.venv`)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install streamlit