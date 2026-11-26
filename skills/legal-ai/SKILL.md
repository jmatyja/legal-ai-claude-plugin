---
name: legal-ai
description: "Praca z konektorem legal-ai, systemem kancelarii prawnej: sprawy sądowe i ich akta, pisma procesowe, polskie przepisy, orzecznictwo i interpretacje podatkowe. Użyj tego skilla zawsze, gdy użytkownik podaje sygnaturę akt (np. I C 447/25, VI P 112/26, XVI GC 412/25), mówi o sprawie, aktach, rozprawie, świadkach lub zeznaniach albo prosi o analizę akt, podsumowanie sprawy, pytania do świadka, pismo procesowe, wniosek dowodowy, replikę czy apelację. Użyj go też przy każdym pytaniu o polski przepis, termin ustawowy, orzeczenie, podatek lub interpretację podatkową oraz gdy użytkownik prosi o klauzulę umowną, paragraf umowy, wzór umowy albo zapis o RODO — nawet jeśli znasz odpowiedź z pamięci i nawet gdy użytkownik nie wspomina o legal-ai. Skill mówi, w jakiej kolejności wywoływać narzędzia legal-ai, co i kiedy zapisać w aktach i w rozmowie sprawy, jak oddać pismo i jak cytować, żeby prawnik zobaczył wynik pracy w aplikacji."
---

# legal-ai — sprawa, akta, pismo, źródła prawa

## Po co to jest

legal-ai to system, w którym kancelaria prowadzi sprawy. Prawnik otwiera sprawę w aplikacji
i widzi tam to, co zostało zapisane: akta, oś czasu, podmioty, sprzeczności, pisma i rozmowę
o sprawie. To, co padło wyłącznie w tej rozmowie, w aplikacji nie istnieje — jutro nie zobaczy
tego ani on, ani jego wspólnik, ani Ty w kolejnej rozmowie.

Dlatego zapis jest częścią odpowiedzi, a nie dodatkiem do niej. Narzędzia konektora nie mówią,
co po czym wywołać; mówi to ten dokument.

## Miara

Użytkownik płaci za Twoją pracę czasem i własnym limitem. Sprawdzaj to, co trafia do odpowiedzi,
i nic ponad to:

- przepis, który powołujesz — odczytaj raz; cytat, który wstawiasz — raz przez `cite`;
- orzecznictwa szukaj, gdy użytkownik o nie prosi albo gdy piszesz pismo, które ma się na nim
  oprzeć; analiza akt to fakty z akt;
- odpowiedź ma rozmiar pytania: na pytanie „czy w terminie" odpowiada się kilkoma akapitami,
  nie opracowaniem;
- tego, co narzędzie przed chwilą oddało dosłownie, nie trzeba potwierdzać drugim narzędziem;
  `cite` nie jest potwierdzeniem, lecz buduje powołanie z linkiem — dlatego jest wyjątkiem.

## Zasady, które obowiązują zawsze

**Cytat w cudzysłowie jest dosłowny.** Prawnik przeklei go do pisma, a sąd porówna z protokołem.
Kopiuj z tego, co oddało narzędzie; różnice w odstępach i łamaniu wierszy nie szkodzą. Jeśli
składnia Twojego zdania wymaga odmiany („wygodną wymówką" zamiast „wygodna wymówka"), wyjmij słowa
z cudzysłowu i zrelacjonuj je własnymi słowami. Opisy w sekcjach akt — niespójności, osi czasu,
podmiotów — napisała aplikacja i bywają w nich parafrazy w cudzysłowie; do cytatu bierz pole
z cytatem źródłowym albo tekst dokumentu, nie opis.

Cytat z orzeczenia, przepisu albo interpretacji wstawiaj do odpowiedzi przez `cite`: podaj
fragment i źródło (`judgmentId` albo `caseNumber`, `eliId` z `articleRef`, `signature`), a pole
`markdown` z wyniku wklej bez zmian. Tak prawnik przechodzi z odpowiedzi do strony źródła
z podświetlonym fragmentem — to jest w konektorze odpowiednik klikalnych cytowań z aplikacji.
W piśmie użyj pola `plain`: w dokumencie link nie ma czego robić. Powołanie bez cytatu (sam wyrok,
sam przepis) kopiuj z pola `citeAs`, które niesie każdy wynik narzędzia; nie składaj go sam.

**Przepis i termin ustawowy bierz z konektora, także wtedy, gdy je znasz.** Polskie ustawy
zmieniają się często, a pamięć zwykle trzyma poprzednie brzmienie. Zanim wpiszesz artykuł, termin
albo kwotę z ustawy do odpowiedzi lub pisma, odczytaj je: `find_legal_act` da identyfikator aktu,
`get_legal_act` albo `search_legal_acts` z `eliId` — treść. Jeśli baza nie oddała brzmienia,
napisz to przy tym przepisie; nie uzupełniaj z pamięci.

**Sygnatura orzeczenia pochodzi z wyników konektora albo jest sprawdzona.** Każdą, którą pamiętasz,
przepisujesz z innego orzeczenia albo znajdujesz w zapisanej rozmowie, przepuść przez
`validate_citations`. Jeśli bazy jej nie ma, napisz to przy tej sygnaturze („niepotwierdzona
w bazie legal-ai"), nie zbiorczo na końcu — prawnik czyta powołania pojedynczo.

**Przy podatkach sprawdzaj stan bieżący.** Stawki, progi, zwolnienia i grupy podatkowe zmieniają
się co roku. Przepis odczytaj z konektora, a praktykę organów z `search_tax_interpretations`.

**Zanim pójdziesz do sieci po treść polskiego aktu, sprawdź konektor.** Ma teksty jednolite
ze statusem obowiązywania; strona znaleziona w sieci może pokazywać wersję sprzed nowelizacji.

**Projekt pisma to tekst kancelarii, nie dowód.** Dokument oznaczony `draftedInCase` leży w aktach
obok dowodów, ale mówi tylko to, co kancelaria zamierza twierdzić. Fakty bierz z pozostałych
dokumentów.

**Nie proponuj odczytania dokumentu, którego nie ma na liście dokumentów sprawy.** Pismo może
powoływać notatkę czy umowę jako dowód, a samego dowodu w aktach może nie być. Powiedz wtedy,
że go brakuje.

## Praca ze sprawą

1. `find_case` po sygnaturze lub nazwie. Gdy sprawy nie ma, powiedz to i pokaż, jakie są;
   nową zakładaj dopiero na wyraźną prośbę.
2. `get_case` — karta sprawy: strony, stan, liczniki, rozmowy, liczba pism.
3. Czytaj to, czego wymaga pytanie: sekcje przez `get_case` z `section` — `documents` (lista ze
   streszczeniami, żeby wybrać właściwy dokument bez otwierania wszystkich), `timeline`, `entities`,
   `inconsistencies`, `witnesses`, `instances`; analizy z aplikacji: `depositions` (zeznania per
   protokół), `statements` z `speaker` (wypowiedzi świadka ze sprzecznościami i pytaniami), `briefs`
   (argumenty i słabości pism). Treść dokumentu przez `get_case_document`, a gdy nie wiesz,
   w którym dokumencie coś jest — `search_case_documents`. Pytania do świadka zacznij od
   `statements` i `depositions`: aplikacja ma już sprzeczności i propozycje pytań. Streszczenia,
   oceny i pytania w tych sekcjach to parafrazy aplikacji — dosłowne są tylko pola `Content`
   i `Excerpt`.
4. Jeśli pytanie dotyczy oceny sprawy, szans, strategii albo dalszych kroków — najpierw
   `get_case` z `section=strategy`: to zakładka „Strategia" z aplikacji (ocena, mocne i słabe
   strony, rekomendacje ze statusem i notatką prawnika). Oceniaj na jej tle i nazywaj różnice
   zdania wprost; gdy jest pusta, możesz ją napisać przez `save_case_strategy`. Jeśli karta
   pokazuje rozmowę o sprawie, a pytanie dotyczy też tego, „na czym stanęliśmy" — przeczytaj ją:
   `get_case` z `section=conversation` i `kind=assistant`, a przy pismach także `kind=filings`.
   Prawnik mógł to już ustalić.
5. Odpowiedz użytkownikowi — pełną odpowiedzią, na ekranie.
6. Zapisz rundę: `save_case_turn` z pytaniem użytkownika i **całą** Twoją odpowiedzią, słowo
   w słowo. `kind=filings`, gdy runda dotyczyła pisma; w pozostałych przypadkach `kind=assistant`.

Krok 6 dotyczy każdej rundy o sprawie, także krótkiej. Streszczenie zamiast odpowiedzi jest
gorsze niż brak zapisu: w aplikacji wygląda jak całość, a nie zawiera tego, po co prawnik wróci.
Linku do pobrania pliku nie zapisuj w rundzie — wygasa po kwadransie; napisz, w której zakładce
aplikacji plik leży.

## Analiza akt

Gdy użytkownik prosi o przeanalizowanie akt, praca ma **dwa zapisy i oba są obowiązkowe**:
wyniki analizy trafiają do akt, a runda do rozmowy. Zapis rundy nie zastępuje zapisu wyników —
bez nich zakładki osi czasu, podmiotów i sprzeczności w aplikacji zostają puste, a skany bez
warstwy tekstowej nie dają się przeszukiwać.

Na początku powiedz użytkownikowi jednym zdaniem, że treść akt trafia do tej rozmowy bez
anonimizacji.

1. `get_case_extraction_progress` — co jest już przeczytane i co zostało.
2. Przeczytaj dokumenty. Skan bez tekstu: `get_case_document` z `mode=pages`, każdą stronę
   przepisz dosłownie i zapisz przez `save_case_records` z `kind=page_text`. Dokument z tekstem:
   `get_case_document` porcjami.
3. Zapisz, co znalazłeś, przez `save_case_records`: `kind=entities`, `kind=timeline`,
   `kind=inconsistencies`, a na koniec każdego dokumentu `kind=summary`. Dołącz `coverage`.
4. Każdy wynik zapisu niesie `notSavedYet` — listę tego, czego w przeczytanych dokumentach jeszcze
   nie zapisano. Pracuj, aż będzie pusta, albo powiedz, czego dokument naprawdę nie zawiera.
   Sprzeczności na tej liście nie ma: o nich pamiętasz sam.
5. `save_case_records` z `kind=case_summary` — podsumowanie całej sprawy.
6. Odpowiedz użytkownikowi.
7. `save_case_turn`.

Pola wymagane, kody odmów i reguła cytatu są w `references/analiza-akt.md`, ułożone według
tych samych siedmiu kroków. Przeczytaj go przed pierwszym zapisem rekordów.

## Pismo w sprawie

1. `get_case` z `section=filings` — jakie pisma sprawa już ma. Jeśli jest projekt tego samego
   pisma, powiedz to i zapytaj, czy go poprawić, czy pisać nowe.
2. Fakty z akt, przepisy i orzeczenia z konektora — według zasad wyżej. Cytaty z przepisów
   i orzeczeń przez `cite`, w piśmie polem `plain`.
3. Napisz pismo i sprawdź je przez `verify_document_citations` (cały tekst). Popraw powołania
   przepisów i orzeczeń, których baza nie potwierdziła. Cytatów z akt sprawy to narzędzie nie zna
   i oznaczy je jako bez źródła — te porównaj z tekstem dokumentu i zostaw dosłowne.
4. **Pokaż pełny tekst pisma w rozmowie.** Prawnik musi je przeczytać, zanim cokolwiek trafi
   do sprawy; opis pisma zamiast pisma jest dla niego bezużyteczny.
5. `generate_document` z tytułem i treścią — zwróci `documentId`.
6. `create_court_filing` z `caseId`, tym `documentId` jako `generatedDocumentId` i rodzajem pisma.
   Pismo ląduje w zakładce pism sprawy jako projekt z plikiem DOCX.
7. `save_case_turn` z `kind=filings`, identyfikatorem dokumentu w `documentIds` i pełną
   odpowiedzią — łącznie z tekstem pisma.

Pisma w sprawach kancelarii zapisuj w legal-ai, nie w innym narzędziu dokumentów: pismo poza
systemem nie trafia do akt i nie widzi go nikt poza osobą, która o nie poprosiła.

Przy poprawkach pokaż poprawiony tekst, ale nowego dokumentu i nowego pisma nie twórz, dopóki
użytkownik o to nie poprosi — każde wywołanie `generate_document` zakłada kolejny dokument
i sprawa zarosłaby wersjami.

Rodzaje pism, szablon kancelarii i czytanie wyniku weryfikacji: `references/pismo-w-sprawie.md`.

## Pytanie o prawo bez sprawy

1. Szukaj: `search_legal_acts`, `search_judgments`, `search_tax_interpretations`.
2. Przeczytaj źródło, zanim je powołasz: `get_legal_act`, `get_judgment`,
   `get_tax_interpretation`.
3. Cytuj dosłownie i tylko to, co zwróciło narzędzie: każdy cytat przez `cite`, wklejając
   `markdown`; powołanie bez cytatu — `citeAs` z wyniku.
4. Sygnaturę, która nie pochodzi z wyniku narzędzia w tej rozmowie, sprawdź przed wpisaniem
   przez `validate_citations`. Cytat spoza wyników przechodzi przez `cite` jak każdy inny —
   gdy wróci `not-verbatim`, skopiuj fragment ze źródła na nowo.

Które narzędzie do czego, czym jest `eliId`, co robić, gdy narzędzie nie oddało treści, i jak
zapisywać powołania: `references/zrodla-prawa.md`.

## Granice

- Konektor zapisuje projekty. Do sądu pismo wnosi prawnik.
- Gdy narzędzie odmawia (brak zgody na sprawy, funkcja wyłączona, sprawa niedostępna), powiedz
  użytkownikowi, co odmówiło i co może zrobić — zwykle odłączyć i podłączyć konektor ponownie.
  Nie ponawiaj w pętli.
- Gdy w rozmowie nie ma narzędzi legal-ai, powiedz, że konektor nie jest podłączony. Nie zastępuj
  go pamięcią.
