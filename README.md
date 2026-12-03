# Symulator nalewania (Filler)

Symulator nalewania do jednej butelki jednym nalewakiem, oparty na sekwencji `FB_FILLER` z programu PLC napełniarki CL100.
Cały symulator to jeden plik: **[index.html](index.html)**. Otwórz go w przeglądarce (potrzebny internet: Three.js r128 i czcionki z CDN).

## Co robi

1. Przyjmuje parametry:
   - doza [ml] i czas nalewania [s], opcjonalnie faza wolna na początku i końcu dawki;
   - pozycja rozpoczęcia dozowania (%MW111) i oczekiwania (%MW109);
   - pozycja dna butelki względem 0 osi nalewaka (0 = najwyższy punkt, wartości rosną w dół);
   - profil butelki jako lista punktów: wysokość, szerokość, długość (wymiary wewnętrzne) i kształt przekroju (elipsa, prostokąt zaokrąglony, prostokąt);
   - pozycja końca nalewaka względem lustra cieczy (+ zanurzenie, − nad lustrem);
   - prędkości zjazdu i powrotu, przyspieszenie osi, opóźnienia z sekwencji.
2. Wylicza nastawy PLC: pozycje pośrednie 1 i 2 (%MW151, %MW110), pozycję końcową dozowania (%MW162), prędkości podnoszenia (%MW150, %MW113, %MW161) i dawkę wstępną (próg startu podnoszenia, DOS 400103). Tor „koniec nalewaka = lustro + offset” przybliża trzema odcinkami prostymi.
3. Odtwarza cykl krok po kroku tak jak `FB_FILLER` CL100 (kroki 300–1200) z modelem przepływu i ruchu osi (profil trapezowy), pokazuje go w 3D i na wykresach: pozycja, zanurzenie, przepływ, prędkość osi, oś czasu faz.
4. Ostrzega o przelaniu, kolizjach (dno, wylot, szyjka, wózek), wyjściu końca nalewaka nad lustro i nieużywanych prędkościach.

Tryb **Ręczne nastawy** pozwala wpisać własne wartości pozycji i prędkości i sprawdzić, jak zachowa się sekwencja.
Parametry zapisują się w przeglądarce (localStorage) i można je eksportować/importować jako JSON.

## Weryfikacja w programie PLC (CL100, `fl1_during_4172_01v021`)

| Rejestr | Zmienna | Parametr FB_FILLER | Znaczenie |
|---|---|---|---|
| %MW109 | wMB_NozzleMinPos | NozzlesPos_Wait | pozycja oczekiwania na kolejny cykl |
| %MW111 | wMB_NozzleMaxPos | NozzlesPos_StartDosing | pozycja rozpoczęcia dozowania |
| %MW151 | wMB_NozzleMiddlePos1 | NozzlesPos_InCycle1 | pozycja pośrednia 1 |
| %MW110 | wMB_NozzleMiddlePos2 | NozzlesPos_InCycle2 | pozycja pośrednia 2 |
| %MW162 | wMB_NozzleMiddlePos3 | NozzlesPos_InCycle3 | pozycja końcowa dozowania (cel kroków 400/450/500) |
| %MW112 | wMB_NozzleSpeed_Down | NozzlesDownSpeed | zjazd: oczekiwanie → start |
| %MW150 | wMB_NozzleSpeedMainDose1 | NozzlesUpSpeedInCycle1 | podnoszenie od pozycji startu (krok 400) |
| %MW113 | wMB_NozzleSpeedMainDose2 | NozzlesUpSpeedInCycle2 | po minięciu %MW110 (krok 450) |
| %MW161 | wMB_NozzleSpeedMainDose3 | NozzlesUpSpeedInCycle3 | po minięciu %MW151 (krok 500) |
| %MW114 | wMB_NozzleSpeed_Up | NozzlesUpSpeedAfterCycle | powrót do oczekiwania (kroki 900/1020/1030) |
| %MW155 | wMB_OpPodnWylewekPrzedCyklem | delayNozzlesUpAfterFirstDose | opóźnienie podnoszenia po dawce wstępnej (krok 340) |
| %MW152 | wMB_OpPodnWylewek | delayNozzlesUpAfterDosin | opóźnienie podnoszenia po dozowaniu (krok 1030) |

Uwagi z analizy kodu:

- **Start podnoszenia** następuje po `flowWC` (dawka > dawka wstępna i < dawka główna, krok 330) i opóźnieniu %MW155. Symulator wylicza dawkę wstępną tak, żeby nalewak oderwał się od pozycji startu w chwili, gdy lustro dojdzie do zadanej odległości.
- **Krok 410 sprawdza najpierw %MW110, potem %MW151.** Przy „naturalnej” kolejności (%MW151 niżej niż %MW110) oś po minięciu %MW151 przechodzi od razu do prędkości %MW161, a %MW113 nie jest używana. Domyślnie symulator przypisuje więc pierwszy punkt załamania do %MW110, a drugi do %MW151 (przełącznik „Przypisanie rejestrów”). Wtedy prędkości działają w kolejności %MW150 → %MW113 → %MW161 bez zmiany programu.
- **Start dozowania w trakcie zjazdu:** CL100 otwiera zawór 50 mm (500 jedn.) przed pozycją startu (krok 310), o ile pozycja startu różni się od %MW151/%MW110/%MW162.
- Pozycje w rejestrach są w 0,1 mm. Dla prędkości przyjęto tę samą skalę (0,1 mm/s) – do potwierdzenia na maszynie.

## Uruchomienie lokalne

Wystarczy otworzyć `index.html`. Do testów z serwerem:

```
python -m http.server 8765
```
