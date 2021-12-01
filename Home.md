# Welcome to the Hungarian Wikipedia-QA wiki!

# A transzformer modelleket finomhangolással lehet egyes feladatok végrehajtására rábírni. Ehhez azonban címkézett tanítóadatok szükségesek.
Megfelelő minőségű, címkézett tanítóadatok nem minden feladathoz állnak rendelkezésre magyar nyelven. Ilyen például a soktízezer kérdés-válasz párt tartalmazó SQUAD adatkészlet is. Szerencsére, a multilinguális modellek, amelyeket többnyelvű gigakorpuszokon tanítottak, képesek arra, hogy az angol, francia, spanyol stb. nyelveken meglévő, finomhangoló adatkészlettel tanított kérdés-válasz modellek magyarul is képesek legyenek válaszolni feltett kérdésekre anélkül, hogy a finomhangolási feladathoz létezne magyar adatkészlet. Feltéve természetesen, hogy az alapkorpusz nyelvei között a magyar is szerepelt. A teljesítménye kissé elmarad a tisztán magyar készlettel tanított modellekétől, de lehetséges megoldást jelent az ilyen feladatok esetén. 

###  Készítsünk olyan megoldást, ami a Wikipédia szócikkekben szereplő információt felhasználva válaszol a feltett kérdésekre!

### Hozzávalók:
* A feltett kérdést értelemző modul 
* Keresési megoldás a magyar Wikipédián
* Többnyelvű, QA finomhangolt modell
* Alkalmazásba vétel megoldásai

