# Nadzorowana klasyfikacja pokrycia terenu na podstawie zdjęć Sentinel-2

Projekt polegał na wykonaniu nadzorowanej klasyfikacji pokrycia terenu z wykorzystaniem danych satelitarnych Sentinel-2 oraz wtyczki **Semi-Automatic Classification Plugin (SCP)** w QGIS.

## Cel projektu

Celem było wydzielenie głównych klas pokrycia terenu na wybranym obszarze oraz ocena dokładności klasyfikacji na podstawie danych referencyjnych (in-situ).

**Wydzielone klasy:**
- Woda
- Pola uprawne
- Zabudowa
- Gleba
- Łąki
- Lasy

## Narzędzia i dane

- **Oprogramowanie:** QGIS + Semi-Automatic Classification Plugin (SCP)
- **Dane wejściowe:** Zobrazowanie Sentinel-2
- **Metoda:** Klasyfikacja nadzorowana (Random Forest)
- **Walidacja:** Dane in-situ

## Przebieg prac

1. Pobranie i przygotowanie zobrazowań Sentinel-2
2. Utworzenie zestawu kanałów (Band set)
3. Zebranie i przygotowanie obszarów treningowych (ROI)
4. Przeprowadzenie klasyfikacji nadzorowanej
5. Ocena dokładności klasyfikacji

## Wyniki

- **Dokładność całkowita (Overall Accuracy):** 81%
- **Współczynnik Kappa:** 0,71

Wyniki wskazują na dobrą jakość klasyfikacji.

### Mapa wynikowa

![Mapa klasyfikacji pokrycia terenu](mapa_klasyfikacji.png)

### Macierz błędów / wyniki walidacji (opcjonalnie)

![Macierz błędów](macierz_bledow.png)


