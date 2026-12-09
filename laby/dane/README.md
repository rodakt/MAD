# Dane do laboratoriów

## gallstone.csv

Źródło: UCI Machine Learning Repository, *Gallstone* (id 1150),
<https://archive.ics.uci.edu/dataset/1150/gallstone-1>, licencja CC BY 4.0.
Praca: I. Esen i in., *Early prediction of gallstone disease with a machine
learning-based method from bioimpedance and laboratory data*, Medicine 103
(2024), <https://doi.org/10.1097/MD.0000000000037258>.

Wartości bez zmian względem pliku `dataset-uci.xlsx` pobranego 2026-12-05;
zmieniony tylko format (xlsx w formacie Strict OOXML, którego pandas
z openpyxl nie czyta, zapisany jako CSV). Kolejność wierszy jak w oryginale:
najpierw wszystkie obserwacje z etykietą 0, potem z etykietą 1.

**Kodowanie etykiety.** `Gallstone Status` = 1 oznacza kamicę, 0 -- grupę
kontrolną. Opis na stronie UCI podaje kodowanie odwrotne i jest błędny:
praca pisze „1 represents a person with gallstones”, kamicę według pracy
ma 90 ze 157 kobiet i 68 ze 162 mężczyzn -- dokładnie tyle osób ma
etykietę 1 w danych -- a klasa 1 ma wyższe CRP i niższą witaminę D,
zgodnie z dyskusją w pracy. Sama praca jest niespójna: podaje 161 chorych
i 158 osób w grupie kontrolnej, choć z jej liczebności według płci
wychodzi 158 chorych. Pisze też o 187 kobietach (187 + 162 = 349, nie 319),
a w tym samym zdaniu o „90 of the 157” -- w danych `Gender` = 1 (kobieta,
jak w pracy i na UCI) ma 157 osób. Z 454 uczestników po wykluczeniu 134
zostaje 320, a nie 319 rekordów, jak podaje praca.

**Cecha z USG.** `Hepatic Fat Accumulation (HFA)` wyznaczono
ultrasonograficznie. W modelu, który ma wspierać decyzję o skierowaniu
na USG, ta cecha nie jest dostępna przed badaniem.

Znane błędy w innych kolumnach (nie poprawione): `Obesity (%)` = 1954
w jednym wierszu i niejednolita definicja tej kolumny; niespójności
TBW = ECW + ICW, ECF/TBW, TBFR + LM = 100, TFC i BMI w kilku wierszach;
pojedyncze wartości nieprawdopodobne (HDL 273, trójglicerydy 1,39,
MM 4,7, ALP 7, GFR ok. 11 przy prawidłowej kreatyninie). CRP = 0
u 39% osób (zapewne poniżej progu oznaczalności).
