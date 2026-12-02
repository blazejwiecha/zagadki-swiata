# Przestrzenna organizacja komórek i transkryptomika

Sekwencjonowanie RNA pojedynczych komórek ujawnia, które geny komórki odczytują, ale wymaga rozdzielenia komórek od tkanki. Wraz z komórkami może zostać utracona informacja o ich pierwotnym położeniu. Transkryptomika przestrzenna zachowuje współrzędne, lecz zwykle obejmuje mniejszą liczbę komórek lub genów. Modele mogą łączyć oba typy danych, ale ich przewidywania zależą od atlasów użytych do nauczenia przestrzennych prawidłowości.

## Runda 83 — LUNA przewiduje układ tkanki z ekspresji genów

Yu i współpracownicy opracowali LUNA (location reconstruction using generative AI), generatywny model dyfuzyjny uczony na danych transkryptomiki przestrzennej. Podczas użycia dostaje profile ekspresji genów komórek pozbawionych współrzędnych i generuje prawdopodobny układ 2D, korzystając z relacji między komórkami wyuczonych w atlasach.

Autorzy odtworzyli atlas MERFISH mysiego mózgu obejmujący 1,23 mln komórek. Model był trenowany na jednym zwierzęciu i zastosowany do danych drugiego, a następnie sprawdzany także dla typów komórek pominiętych w treningu. W porównaniu obejmującym 31 skrawków kory ruchowej z 118 tys. komórek średnia korelacja rang przewidywanych i referencyjnych położeń wyniosła 0,448; dla najlepszego porównywanego modelu wyniosła 0,275.

LUNA została też użyta do przypisania lokalizacji jądrom nieprzypisanym przestrzennie w Slide-tags oraz do mysiego modelu choroby Parkinsona. W tym ostatnim przypadku model wytrenowano na tkance kontrolnej; przewidziane położenia patologicznych skupisk α-synukleiny były zgodne z niezależnym barwieniem immunologicznym.

## Jak odczytywać ten wynik

LUNA nie odzyskuje po fakcie bezpośrednio zmierzonych współrzędnych konkretnej komórki, które utracono w procesie rozdzielania tkanki. Model losuje układ zgodny z ekspresją genów i przestrzennymi prawidłowościami zapamiętanymi z atlasów. Jego siłą jest generowanie spójnych hipotez o rozmieszczeniu komórek i niepewności przewidywań. To może pomóc odtworzyć architekturę populacji, ale należy odróżnić przewidywany układ od obserwacji mikroskopowej.

## Ograniczenia

- Obecna metoda rekonstruuje położenia w 2D; rzeczywista tkanka jest trójwymiarowa.
- Wynik zależy od danych referencyjnych i podobieństwa tkanek treningowych oraz badanych; przy dużym przesunięciu rozkładu model może wymagać dostrojenia.
- Model wymaga wspólnego panelu genów między danymi referencyjnymi i testowymi.
- Walidacja opiera się głównie na atlasach mysiego mózgu. Przykład Parkinsona dotyczy mysiego modelu i nie jest walidacją diagnostyczną u ludzi.
- Predykcja może być wiarygodna populacyjnie, a jednocześnie nie wskazywać rzeczywistego położenia każdej pojedynczej komórki.

**Źródło:** Yu et al. (2026), *Nature Methods*, [DOI](https://doi.org/10.1038/s41592-026-03332-2), Open Access, opublikowany 1 grudnia 2026. [Dziennik rundy 83](../research-log/2026-12-02-round-83.md).
