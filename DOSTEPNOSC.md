# Dostępność: CappyTronic

Cel: WCAG 2.2, poziom AA. Wzorzec: cappy-a11y v1.
Ostatni przegląd: 2026-12-27 (axe-core w Chrome, skrypt przechodzący ekran startowy klawiszem Tab, szerokość 320 px czyli powiększenie 400%).

Czytnik ekranu (NVDA) i test ręczny: jeszcze nie wykonane.

Błędy WCAG w axe przed i po poprawkach: 132 → 0. Liczone łącznie na 40 ekranach, po polsku i angielsku, przy 1280 i 320 px. Test automatyczny wykrywa tylko część problemów.

## Spełnione

- [x] Jest link „Przejdź do treści” (2.4.1), główny obszar strony, nagłówek główny (1.3.1)
- [x] Język strony zmienia się razem z PL/EN (3.1.1)
- [x] Klawisz Tab na ekranie startowym przechodzi przez 70 elementów i wraca na początek. Każdy ma nazwę (2.1.1, 2.1.2, 4.1.2)
- [x] Sprawdzone okno ma nazwę, przejmuje fokus, zamyka się klawiszem Esc, oddaje fokus przyciskowi (2.4.3, 4.1.2)
- [x] „Lista elementów” pokazuje słowami części i przewody. Można z niej łączyć nóżki, usuwać i zaznaczać bez myszy (1.1.1, 2.1.1, 2.5.7)
- [x] Page Down i Page Up chodzą po częściach, strzałki je przesuwają, a czytnik słyszy nazwę i położenie
- [x] Ikony w pasku mają nazwy także na telefonie
- [x] Zielone i czerwone przyciski mają czytelny kontrast
- [x] Klawiatura na dalszych ekranach: skrypt przeszedł klawiszem Tab 10 ekranów. Nigdzie się nie zaciął, a każdy element ma nazwę (2.1.1, 2.1.2, 4.1.2)
- [x] Okna: Esc zamyka sprawdzone okno (2.1.2)

## Do zrobienia

- [ ] Test z NVDA i ręczny test klawiaturą.

## Znane ograniczenia

- Setki otworów płytki stykowej nie są na liście nóżek, bo byłaby za długa. Części łączy się wprost ze sobą.

## Zgłaszanie problemów

Problemy z dostępnością: zakładka Issues w tym repozytorium albo kontakt przez cappysoft.pl.
