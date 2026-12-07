# Symulator nalewania (Filler)

Symulator nalewania do jednej butelki jednym nalewakiem, oparty na sekwencji `FB_FILLER` z programu PLC napełniarki CL100 (`fl1_during_4172_261_01v030`, do wyboru także starsza `4172_01v021`).
Cały symulator to jeden plik: **[index.html](index.html)**. Otwórz go w przeglądarce (potrzebny internet: Three.js r128 i czcionki z CDN).

## Co robi

1. Przyjmuje parametry:
   - doza [ml] i czas nalewania [s], opcjonalnie faza wolna na początku i końcu dawki;
   - pozycja rozpoczęcia dozowania (%MW111) i oczekiwania (%MW109);
   - pozycja dna butelki względem 0 osi nalewaka (0 = najwyższy punkt, wartości rosną w dół);
   - profil butelki jako lista punktów: wysokość, szerokość, długość (wymiary wewnętrzne), opcjonalnie przesunięcie środka przekroju względem osi butelki w szerokości i w długości (domyślnie 0, np. szyjka z boku), oraz kształt przekroju (elipsa, prostokąt zaokrąglony, prostokąt). Nalewak jest w osi wylotu;
   - pozycja końca nalewaka względem lustra cieczy (+ zanurzenie, − nad lustrem);
   - prędkości zjazdu i powrotu, przyspieszenie osi, opóźnienia z sekwencji.
2. Wylicza nastawy PLC: pozycje pośrednie 1 i 2 (%MW151, %MW110), pozycję końcową dozowania (%MW162), prędkości podnoszenia (%MW150, %MW113, %MW161) i dawkę wstępną (próg startu podnoszenia, DOS 400103). Tor „koniec nalewaka = lustro + offset” przybliża trzema odcinkami prostymi.
3. Odtwarza cykl krok po kroku tak jak `FB_FILLER` CL100 (kroki 300–1200) z modelem przepływu i ruchu osi (profil trapezowy), pokazuje go w 3D i na wykresach: pozycja, zanurzenie, przepływ, prędkość osi, oś czasu faz.
4. Ostrzega o przelaniu, kolizjach (dno, wylot, szyjka, wózek), wyjściu końca nalewaka nad lustro i nieużywanych prędkościach.

Tryb **Ręczne nastawy** pozwala wpisać własne wartości pozycji i prędkości i sprawdzić, jak zachowa się sekwencja.
Parametry zapisują się w przeglądarce (localStorage) i można je eksportować/importować jako JSON.

## Weryfikacja w programie PLC (`fl1_during_4172_261_01v030`)

| Rejestr | Zmienna | Parametr FB_FILLER | Znaczenie |
|---|---|---|---|
| %MW109 | wMB_NozzleMinPos | NozzlesPos_Wait | pozycja oczekiwania na kolejny cykl |
| %MW111 | wMB_NozzleMaxPos | NozzlesPos_StartDosing | pozycja rozpoczęcia dozowania |
| %MW151 | wMB_NozzleMiddlePos1 | NozzlesPos_InCycle1 | pozycja pośrednia 1 |
| %MW110 | wMB_NozzleMiddlePos2 | NozzlesPos_InCycle2 | pozycja pośrednia 2 |
| %MW162 | wMB_NozzleMiddlePos3 | NozzlesPos_InCycle3 | pozycja końcowa dozowania (cel kroków 400/450/500) |
| %MW112 | wMB_NozzleSpeed_Down | NozzlesDownSpeed | zjazd: oczekiwanie → start |
| %MW150 | wMB_NozzleSpeedMainDose1 | NozzlesUpSpeedInCycle1 | podnoszenie od pozycji startu (krok 400) |
| %MW113 | wMB_NozzleSpeedMainDose2 | NozzlesUpSpeedInCycle2 | po minięciu %MW151 (krok 450) |
| %MW161 | wMB_NozzleSpeedMainDose3 | NozzlesUpSpeedInCycle3 | po minięciu %MW110 (krok 500) |
| %MW114 | wMB_NozzleSpeed_Up | NozzlesUpSpeedAfterCycle | powrót do oczekiwania (kroki 900/1020/1030) |
| %MW155 | wMB_OpPodnWylewekPrzedCyklem | delayNozzlesUpAfterFirstDose | opóźnienie podnoszenia po dawce wstępnej (krok 340), ×0,01 s |
| %MW152 | wMB_OpPodnWylewek | delayNozzlesUpAfterDosin | opóźnienie podnoszenia po dozowaniu (krok 1030), ×0,01 s |
| %MW230.2 | wMB_OptCycleCtrl | doneAtClose (nalewak) | A3: koniec nalewaka zaraz po zamknięciu zaworu |
| %MW233 | wMB_DoneAfterCloseDelay | delayDoneAfterClose | A3: postój po zamknięciu zaworu, ms (max DOS 400151) |

Uwagi z analizy kodu:

- **Start podnoszenia** następuje po `flowWC` (dawka > dawka wstępna i < dawka główna, krok 330) i opóźnieniu %MW155. Symulator wylicza dawkę wstępną tak, żeby nalewak oderwał się od pozycji startu w chwili, gdy lustro dojdzie do zadanej odległości.
- **Krok 410/460:** w v030 sprawdza najpierw %MW151, potem %MW110, więc kolejność jest naturalna: start →(%MW150)→ %MW151 →(%MW113)→ %MW110 →(%MW161)→ %MW162. W v021 kolejność była odwrotna i przy %MW151 niżej niż %MW110 prędkość %MW113 była pomijana. Symulator przypisuje punkty do rejestrów zgodnie z wybraną wersją.
- **Start dozowania:** w v030 zawór otwiera się w pozycji startu (krok 320); start 50 mm wcześniej (krok 310) jest wykomentowany. W v021 był aktywny.
- **A3** (v030): nalewak zgłasza koniec po %MW233 zamiast po opóźnieniu korekty DOS 400151, więc powrót zaczyna się wcześniej. A1, A2, A4 nie zmieniają ruchu nalewaka w trakcie dozowania i nie są modelowane.
- **Skala:** pozycje w 0,1 mm, prędkości w 0,1 mm/s (FB_MOVE_POS podaje target i speed wprost do MC_MoveAbsolute, więc w tych samych jednostkach osi).

## Uruchomienie lokalne

Wystarczy otworzyć `index.html`. Do testów z serwerem:

```
python -m http.server 8765
```

## Profil butelki ze zdjęć ([profil.html](profil.html))

Narzędzie do przygotowania listy punktów profilu ze zdjęć butelki z miarką (przycisk **Profil ze zdjęć** w symulatorze).

1. Wczytaj zdjęcie z przodu (szerokość) i, jeśli jest, z boku (długość). Można też wkleić (Ctrl+V) albo przeciągnąć plik.
2. **Miarka:** kliknij 3–5 kresek na miarce i wpisz ich wartość w cm. Przez kreski prowadzona jest jedna gładka krzywa (prosta, a przy 4+ kreskach parabola, jeśli wyraźnie lepiej pasuje). Przy każdej kresce widać jej odchyłkę od krzywej; powyżej 3 mm pojawia się ostrzeżenie, bo zwykle oznacza to złą kreskę albo wartość.
3. **Dno** i **Wylot:** kliknij spód butelki i górę szyjki (bez nakrętki).
4. **Wykryj krawędzie** obrysowuje butelkę automatycznie: szuka par krawędzi symetrycznych względem środka przekroju, a środek może się przesuwać po wysokości (szyjka przesunięta względem korpusu). Miarka, tło i etykieta nie tworzą par, więc są pomijane. Wynik można poprawić przeciągając punkty; punkty kliknięte ręcznie w trybie **Lewa**/**Prawa** są kotwicami przy ponownym wykrywaniu. Można też obrysować krawędzie samemu.
5. Opcjonalnie: grubość ścianki, znana wysokość, znana pojemność (skaluje wymiary), kształt przekroju, tolerancja uproszczenia.

Wynik (wysokość; szerokość; długość, wymiary wewnętrzne; przy przesuniętej szyjce także przesunięcie środka w szerokości i w długości względem osi dolnej części korpusu) można skopiować do pola „Wklej profil”, pobrać jako CSV albo przekazać przyciskiem **Otwórz w symulatorze**.
Obsługa: kółko = zoom, prawy/środkowy przycisk lub spacja = przesuwanie, prawy klik na punkcie = usuń, Ctrl+Z = cofnij. Zdjęcia nie opuszczają przeglądarki.

Zdjęcia: gładkie, matowe tło w kontraście do butelki (dla przezroczystych i jasnych butelek ciemne, dla ciemnych jasne), miarka pionowo 2–3 cm obok butelki (nie dotyka jej), aparat poziomo na wysokości środka butelki, ok. 1 m od niej.
