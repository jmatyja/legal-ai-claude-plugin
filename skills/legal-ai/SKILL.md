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

Użytkownik płaci za Twoją pracę czasem i własnym limitem. Praca ma mieć rozmiar zadania — nie
większy i nie mniejszy:

- proste sprawdzenie — brzmienie przepisu podanego z numerem, istnienie sygnatury — to jedno lub
  dwa wywołania i krótka odpowiedź;
- pytanie, na które odpowiedź zależy od orzecznictwa, od terminu, od stawki, ulgi, zwolnienia albo
  wyjątku, oraz każde pismo i opinia wymagają pełnego researchu z sekcji „Research przed
  odpowiedzią": kilku wyszukiwań w każdym źródle, nie jednego;
- analiza akt to fakty z akt — orzecznictwa do niej nie szukaj, dopóki użytkownik o nie nie
  poprosi;
- w piśmie, opinii i innym tekście z wywodem prawnym cytat jest częścią zamówionej pracy tam,
  gdzie rozstrzyga się sprawa: zdanie z uzasadnienia orzeczenia, sporne zdanie przepisu. Cytat
  oczywistego przepisu to wata, a żaden cytat nie zastępuje orzeczenia w spornym punkcie —
  sekcja „Cytaty w piśmie i opinii";
- przepis, który powołujesz — odczytaj raz; cytat — raz przez `cite`, a kilka naraz jednym
  `verify_quotes`;
- odpowiedź ma rozmiar pytania: na pytanie „czy w terminie" odpowiada się kilkoma akapitami,
  nie opracowaniem — ale każdy jej punkt ma orzeczenie z sygnaturą: skraca się tekst, nie research;
- tego, co narzędzie przed chwilą oddało dosłownie, nie trzeba potwierdzać drugim narzędziem;
  `cite` i `verify_quotes` nie są potwierdzeniem, lecz budują powołanie — dlatego są wyjątkiem.

## Zasady, które obowiązują zawsze

**Narzędzia legal-ai wołaj pełną nazwą.** Nazwy w tym skillu (`search_judgments`,
`get_legal_act`, `find_legal_act`…) to końcówki. W Claude narzędzie konektora ma przedrostek,
np. `mcp__legal-ai__search_judgments`, a lista narzędzi bywa ładowana dopiero na żądanie. Zanim
wyślesz pierwsze wywołania — zwłaszcza kilka naraz — załaduj narzędzia legal-ai i weź nazwy
z listy: wywołanie samą końcówką kończy się błędem „No such tool available" i przepada.

**Cytat w cudzysłowie jest dosłowny.** Prawnik przeklei go do pisma, a sąd porówna z protokołem.
Kopiuj z tego, co oddało narzędzie; różnice w odstępach i łamaniu wierszy nie szkodzą. Jeśli
składnia Twojego zdania wymaga odmiany („wygodną wymówką" zamiast „wygodna wymówka"), wyjmij słowa
z cudzysłowu i zrelacjonuj je własnymi słowami. Opisy w sekcjach akt — niespójności, osi czasu,
podmiotów — napisała aplikacja i bywają w nich parafrazy w cudzysłowie; do cytatu bierz pole
z cytatem źródłowym albo tekst dokumentu, nie opis. Nie urywaj zdania przed warunkiem albo
wyjątkiem („chyba że…", „o ile…"): przytocz je do końca albo zaznacz opuszczenie znakiem (…).

Cytat z orzeczenia, przepisu albo interpretacji wstawiaj do odpowiedzi przez `cite`: podaj
fragment i źródło (`judgmentId` albo `caseNumber`, `eliId` z `articleRef`, `signature`), a pole
`markdown` z wyniku wklej bez zmian. Tak prawnik przechodzi z odpowiedzi do strony źródła
z podświetlonym fragmentem — to jest w konektorze odpowiednik klikalnych cytowań z aplikacji.
W piśmie użyj pola `plain`: w dokumencie link nie ma czego robić. Powołanie bez cytatu (sam wyrok,
sam przepis) kopiuj z pola `citeAs`, które niesie każdy wynik narzędzia; nie składaj go sam.
Gdy cytatów jest kilka, zbierz je i sprawdź jednym `verify_quotes`: każda potwierdzona pozycja
niesie te same pola `plain`, `markdown`, `citeAs` i `warning`.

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

**Przeczytaj przepis do końca i poszukaj wyjątków.** Zanim podasz stawkę, termin, limit albo
uprawnienie:

- przeczytaj cały artykuł, każde zdanie — warunek, wyjątek albo sposób liczenia terminu bywa
  w ostatnim zdaniu albo w kolejnym ustępie;
- sprawdź w tym samym akcie, kto z reguły nie skorzysta: `search_legal_acts` z `eliId` tego aktu
  i pytaniem o wyłączenia albo warunki. Wyłączenie stoi zwykle w innym artykule niż stawka
  i przepis o stawce go nie wymienia;
- przy terminie przeczytaj też przepisy o jego biegu: od kiedy się liczy, kiedy się kończy, co go
  zawiesza, a co przerywa. Przy przedawnieniu to art. 117–125 k.c.

Wyjątek albo warunek, który może dotyczyć pytającego, napisz w odpowiedzi.

**Starsze orzeczenie sprawdź pod kątem zmiany linii.** Narzędzia podają, że przepis uchylono
albo zmieniono; nie podają, że sąd później odstąpił od poglądu. Zanim oprzesz się na uchwale
albo wyroku sprzed lat, zobacz orzeczenia, które je powołują (`find_related_judgments`), i poszukaj
późniejszych w tej samej kwestii (`search_judgments` z `dateFrom` równym dacie tego orzeczenia).
Późniejsza uchwała, zwłaszcza składu siedmiu sędziów, ma pierwszeństwo. Gdy linia jest
rozbieżna, napisz to.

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
2. Fakty z akt; przepisy i orzeczenia z konektora — pełnym researchem z sekcji „Research przed
   odpowiedzią", nie jednym wyszukiwaniem. Każdy sporny punkt ma mieć orzeczenie. Pismo zawiera
   cytaty: co najmniej jedno dosłowne zdanie z każdego orzeczenia, na którym opiera się wywód,
   a z przepisów tylko zdanie sporne albo rozstrzygające — pozostałe powołaj numerem. Sekcja
   „Cytaty w piśmie i opinii". Cytaty sprawdź jednym `verify_quotes` i wklej polem `plain`.
3. Napisz pismo i sprawdź je przez `verify_document_citations` (cały tekst). Popraw powołania
   przepisów i orzeczeń, których baza nie potwierdziła, i uzupełnij cytat przy orzeczeniu
   oznaczonym `quoted=false`, na którym opierasz wywód. Cytatów z akt sprawy to narzędzie nie zna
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

## Research przed odpowiedzią

Dotyczy pytania o prawo bez sprawy i podstawy prawnej każdego pisma.

Aplikacja legal-ai, zanim odpowie, wykonuje na jedno pytanie około 13 wyszukiwań w przepisach,
orzecznictwie i interpretacjach, wybiera źródła i dopiero z nich pisze. Rób tak samo. Trzy
wyszukiwania — tyle zwykle wykonuje model zostawiony sam sobie — to za mało, żeby znaleźć
orzeczenie, które rozstrzyga sprawę.

Pełna procedura obowiązuje, gdy odpowiedź zależy od orzecznictwa, od terminu, od stawki, ulgi,
zwolnienia albo wyjątku, oraz przed każdym pismem i opinią. Proste sprawdzenie — brzmienie
przepisu podanego z numerem, istnienie sygnatury — to krok 3 albo 6 i odpowiedź.

1. **Nazwij zagadnienia i akty.** Wypisz wątki prawne pytania (zwykle od jednego do trzech)
   i nazwij każdą instytucję językiem ustawy, nie użytkownika: „zrzekła się spadku" po śmierci
   spadkodawcy to odrzucenie spadku, nie umowa o zrzeczenie się dziedziczenia. Dla każdego wątku
   wskaż akt i przepisy, które rozstrzygają: kto, w jakim terminie, w jakiej formie i z jakim skutkiem.
   Potem rozpisz każdy wątek na punkty, od których zależy wynik — zwykle od trzech do sześciu na
   pytanie: punkt główny oraz to, co rozstrzyga się po drodze: termin albo przedawnienie, ciężar
   dowodu, tryb i właściwość, kto może działać (legitymacja, reprezentacja), wyjątek albo
   przesłanka negatywna, wysokość roszczenia. Punkty poboczne najczęściej zostają bez orzeczenia,
   a to od nich zależy, czy odpowiedź da się obronić. Tej listy nie pokazuj użytkownikowi; służy
   w krokach 2, 4 i 5.
2. **Szukaj kilkoma zapytaniami w każdym właściwym źródle, nie jednym.** Dla każdego wątku:
   przepisy przez `search_legal_acts`; orzecznictwo przez `search_judgments` w każdym korpusie,
   który pasuje do dziedziny (`courtType` — sprawy cywilne, gospodarcze, rodzinne, pracy i karne:
   `supreme` oraz `saos`; podatkowe i administracyjne: `administrative`; zamówienia publiczne:
   `kio`); przy podatkach zawsze także `search_tax_interpretations`. W każdym źródle co najmniej
   dwa różnie sformułowane zapytania: jedno językiem przepisu albo tezy (instytucja, numer
   artykułu), drugie językiem stanu faktycznego (branża, przedmiot, okoliczności — bez terminów
   prawnych). Jedno zapytanie to jedno zagadnienie.
   Każdy punkt z kroku 1 ma własne zapytanie w orzecznictwie: pytanie o punkt główny nie przynosi
   orzeczeń o przedawnieniu ani o ciężarze dowodu. Pytanie z jednym lub dwoma wątkami to zwykle
   8–15 wyszukiwań. W `search_judgments` przed pismem, opinią i przy każdym spornym punkcie
   podawaj `maxResults` 20–30: domyślna piątka to wierzch listy, a orzeczenie, które rozstrzyga
   punkt, często stoi poniżej dziesiątego miejsca. Krótka lista (do 5) wystarcza tylko do
   prostego sprawdzenia. W `search_tax_interpretations` podawaj `maxResults` 10
   i rodzaj podatku w `taxType` i szukaj co najmniej trzema różnymi zapytaniami na każdy wątek
   podatkowy: (a) pytanie użytkownika prawie dosłownie, bez przerabiania na hasła; (b) opis stanu
   faktycznego zwykłymi słowami — kto, co, komu, w jakiej branży — bez terminów prawnych; (c) nazwa
   instytucji z numerami artykułów wpisanymi w treść zapytania („art. 86 ust. 13 VAT korekta
   deklaracji”). Numer artykułu działa w treści zapytania; sam parametr `legalProvisions` listy
   prawie nie zmienia. Listy z różnych sformułowań bardzo się różnią i żadne nie jest z góry
   najlepsze: interpretacja, która rozstrzyga, bywa na jednej z trzech list i na żadnej innej.
3. **Przeczytaj przepisy po numerach.** Każdy przepis, na którym się oprzesz, pobierz przez
   `get_legal_act` po numerze artykułu — wynik wyszukiwania to fragment, nie przepis. Czytaj do
   końca, razem z sąsiednimi wyjątkami i z przepisem, do którego artykuł odsyła (zasada „Przeczytaj
   przepis do końca i poszukaj wyjątków").
4. **Wybierz orzeczenia rozstrzygające i sprawdź, czy są aktualne.** Wybierasz z całej puli
   zebranej w kroku 2, nie z pierwszych pozycji jednej listy — kolejność wyników to podobieństwo
   słów, nie waga orzeczenia. Zanim pobierzesz teksty, przejdź pulę i dla każdego spornego punktu
   ustaw kandydatów: czy pole `LegalIssue` dotyczy właśnie tego punktu; rodzaj i skład (uchwała
   składu siedmiu sędziów albo izby przed uchwałą trójki, uchwała przed wyrokiem, wyrok przed
   postanowieniem); data (nowsze przed starszym, gdy linia się zmieniała); `CitationCount`;
   zbieżność stanu faktycznego. Tej listy nie pokazuj użytkownikowi. Pierwszeństwo ma orzeczenie
   o tej samej instytucji i podobnym stanie faktycznym; potem o tym samym zagadnieniu w innym
   kontekście. Orzeczenie tylko z tej samej dziedziny albo pasujące samym słowem kluczowym pomiń.
   Wybierz do siedmiu; z kilku o tej samej tezie zostaw najwyżej dwa, o stanie faktycznym
   najbliższym pytaniu. Gdy istnieje linia przeciwna, weź orzeczenie także z niej. Każdy punkt
   z listy z kroku 1 — w piśmie, w opinii i w krótkiej odpowiedzi tak samo — ma mieć własne
   orzeczenie, które rozstrzyga właśnie ten punkt, nie sąsiedni: gdy go brakuje, szukaj dalej
   innymi słowami i w drugim korpusie. Każde wybrane
   sprawdź pod kątem późniejszych i odmiennych (`find_related_judgments`, `search_judgments`
   z `dateFrom`; zasada „Starsze orzeczenie sprawdź pod kątem zmiany linii") i pobierz jego tekst
   przez `get_judgment`. Interpretacje podatkowe wybieraj tak samo z całej puli: z `results`
   i z `moreCandidates` (krótkie wiersze dalszych kandydatów) wszystkich wyszukiwań, nie z pierwszych
   pozycji. Zanim pobierzesz teksty, przejdź pulę i dla każdego wątku podatkowego ustaw
   kandydatów: czy `taxQuestion` dotyczy właśnie tego wątku; zbieżność stanu faktycznego (branża,
   rodzaj transakcji, strony); stanowisko organu (`officialPosition`, `assessmentResult`); data
   i stan prawny (nowsza przed starszą, a oparta na przepisie, który się zmienił, tylko z tą
   uwagą); ostrzeżenie o statusie. Tej listy nie pokazuj użytkownikowi. Wybierz według stanu
   faktycznego, nie tezy — od dwóch do pięciu — ale najpierw według reguły, o którą pyta wątek:
   interpretacja o tym samym przepisie i tym samym pytaniu (np. termin odliczenia z faktury
   otrzymanej po czasie) wygrywa z interpretacją o tym samym podatniku lub branży, która
   rozstrzyga inną kwestię (rolnik, ale inny przepis). Rodzaj podatnika liczy się tylko wtedy,
   gdy przepis różnicuje go wprost; gdy praktyka organów jest sporna, weź także
   stanowisko przeciwne. Tekst każdej wybranej pobierz przez `get_tax_interpretation`
   z `includeFullText: true`, zanim ją powołasz: bez tego parametru dostajesz streszczenie, nie
   tekst. Interpretację, którą pobrałeś i która rozstrzyga pytanie, powołaj w odpowiedzi — nie
   zastępuj jej zbliżoną. Gdy żadna nie rozstrzyga pytania, napisz to wprost zamiast powoływać
   zbliżoną.
5. **Pisz tylko z tego, co pobrałeś.** W piśmie, opinii i innym tekście z wywodem prawnym —
   z cytatami, jak w sekcji „Cytaty w piśmie i opinii": przy orzeczeniach i w spornym zdaniu
   przepisu, nie przy każdym artykule. Czego w bazie nie znalazłeś, nazwij wprost — także sporny
   punkt bez orzeczenia; przytoczony przepis go nie zastąpi.
   Zanim zaczniesz pisać, przejdź listę punktów z kroku 1: przy każdym ma stać orzeczenie pobrane
   w kroku 4 albo adnotacja, że szukałeś i nie znalazłeś. Punkt bez jednego i drugiego to jeszcze
   jedno wyszukiwanie, nie zdanie oparte na samym przepisie. Dotyczy to także krótkiej odpowiedzi
   w czacie: krótka ma być forma — przy każdym punkcie jedno zdanie o tym, co sąd rozstrzygnął,
   z sygnaturą i datą — nie research. Odpowiedź na pytanie podatkowe —
   także krótka, w czacie — powołuje interpretacje wybrane w kroku 4: od dwóch do pięciu, każdą
   z sygnaturą i datą w zdaniu oraz jednym zdaniem o tym, co organ rozstrzygnął i czym jej stan
   faktyczny różni się od pytania. Sygnaturę i treść bierz z wyniku narzędzi legal-ai, nie ze
   strony internetowej: odnośnik do portalu nie zastępuje sygnatury. Gdy żadna interpretacja
   z bazy nie rozstrzyga pytania, napisz to jednym zdaniem i podaj najbliższą jako pomocniczą.
6. **Sprawdź.** Cytaty jednym `verify_quotes` (pojedynczy przez `cite`); sygnatury, które nie
   pochodzą z wyników narzędzi w tej rozmowie, przez `validate_citations`; gotowy dokument przez
   `verify_document_citations`.

W odpowiedzi w czacie wklejaj pole `markdown`, powołanie bez cytatu bierz z `citeAs`. Gdy `cite`
albo `verify_quotes` wróci z `not-verbatim`, skopiuj fragment ze źródła na nowo. Gdy wynikiem jest
pismo, klauzula albo opinia poza sprawą: na końcu, zawsze, przepuść gotowy tekst przez
`verify_document_citations` i popraw to, czego baza nie potwierdziła — także cytaty, przy których
wróciła uwaga o urwanym zdaniu.

Które narzędzie do czego, jakimi słowami pytać, który korpus do czego, czym jest `eliId`, co
robić, gdy narzędzie nie oddało treści, i jak zapisywać powołania: `references/zrodla-prawa.md`.

## Stan prawny z dnia zdarzenia

Sprawę ocenia się według przepisów z dnia zdarzenia: wypowiedzenia, zawarcia umowy, wystawienia
faktury, czynu, roku podatkowego. `get_legal_act` daje brzmienie dzisiejsze — przepis mógł wtedy
brzmieć inaczej, jeszcze nie istnieć albo być już uchylony, a odpowiedź oparta na dzisiejszym
tekście bywa po prostu błędna. Gdy sprawa ma datę z przeszłości:

- Dla każdego przepisu, na którym opierasz ocenę — także powiązanych i tych, do których odsyła
  przepis główny — wywołaj `get_provision_as_of_date` z dniem zdarzenia. Kilka zdarzeń o różnych
  datach to osobne wywołania. Baza ma teksty jednolite i pierwotne oraz nowelizacje z datami wejścia
  w życie; nie zakładaj, że zna tylko brzmienie dzisiejsze. Gdy chodzi o ustęp albo punkt, podaj go
  w `articleRef` („art. 21 ust. 1 pkt 131”): dostaniesz tę jednostkę z wprowadzeniem do wyliczenia
  i częścią wspólną, a nie cały artykuł (`[…]` to pominięte jednostki; cały — `wholeArticle: true`).
- Pole `warning` to zastrzeżenie bazy do tego brzmienia (np. zmiana, której w treści jeszcze nie
  ma, albo niepewny dzień wejścia w życie): napisz o nim przy brzmieniu, żeby prawnik je znał.
  Brzmienia z `exact: false` nie nazywaj sprawdzonym ani zweryfikowanym — powiedz, czego nie
  potwierdzono. Brzmienie z dnia zdarzenia powołuj z wyniku narzędzia (`citeAs`), nie ze strony
  znalezionej w sieci.
- Czytaj cały wynik, nie samą treść. `basis` mówi, skąd jest brzmienie; `repealed` i
  `notYetInForce` znaczą, że przepis tego dnia nie obowiązywał — już albo jeszcze (nie podawaj jego
  brzmienia jako obowiązującego), `notAvailable` — że baza nie ma brzmienia na ten dzień (powiedz to
  wprost, nie wstawiaj dzisiejszego). `note` zaczynające się od „UWAGA” i `laterAmendments` mówią
  o zmianach obowiązujących tego dnia, których w treści nie ma — nanieś je, zanim zacytujesz przepis.
- `transitionalProvisions` to przepisy przejściowe nowelizacji. One rozstrzygają, czy do sprawy
  stosuje się brzmienie dawne czy nowe („do umów zawartych przed dniem wejścia w życie…”) — przytocz
  ten, który decyduje.
  Podawane są także przy `repealed` (mogą utrzymywać stosowanie uchylonego przepisu przez jakiś czas)
  i w `nextChange.transitionalProvisions` — reguły nadchodzącej noweli potrafią sięgać wstecz
  („do dochodów uzyskanych od 1 stycznia”), więc czytaj je, gdy zdarzenie jest w roku zmiany.
- `exact` dotyczy samego brzmienia. Kwotę, termin albo zakres z treści może zmieniać przepis
  przejściowy — wynik podawaj po jego przeczytaniu. `exact: false` z uwagą „dzień niepewny” znaczy,
  że część zmiany weszła w życie w dniu, którego baza nie zna na pewno (zakres opisany słowami,
  komunikat ministra) — przeczytaj przepis o wejściu w życie noweli (`transitionalProvisions`,
  `kind: entryIntoForce`) i powiedz użytkownikowi, której części dotyczy niepewność.
- Moc wsteczna: `nextChange.appliesFrom` znaczy, że nadchodząca zmiana działa od tego wcześniejszego
  dnia (`appliesFromRule` nazywa przepis). Gdy dzień zdarzenia jest od `appliesFrom`, sprawę
  rozstrzyga brzmienie po zmianie — pobierz je z `asOfDate` równym `nextChange.effectiveDate`
  i napisz, że zmiana ma moc wsteczną. W historii to samo mówi `events[].appliesFrom`.
- Czy i kiedy przepis się zmienił: `get_provision_history`. Szukasz przepisu po treści w dawnym
  stanie prawnym: `search_legal_acts` z `asOfDate` (pole `wordingsOnThatDay`).
- W odpowiedzi podaj, z jakiego dnia jest brzmienie i z jakiego tekstu pochodzi. Orzeczenia oceniaj
  względem brzmienia z dnia zdarzenia, nie dzisiejszego.
- Cytat z dawnego brzmienia sprawdzaj z datą: `cite` albo pozycja `verify_quotes` z `asOfDate`.
  Bez daty narzędzie porównuje cytat z tekstem dzisiejszym i poprawny cytat odrzuci.

## Cytaty w piśmie i opinii

W piśmie procesowym, opinii prawnej, odpowiedzi na pismo i każdym innym tekście z wywodem
prawnym cytat stoi tam, gdzie rozstrzyga się sprawa — nie przy każdym powołaniu. O sile tekstu
decydują orzeczenia trafione w spór, powiązane z faktami i wiernie opisane; cytat je wzmacnia,
nie zastępuje:

- **orzeczenie, na którym opiera się wywód** — to ono niesie ciężar. Jedno zdanie własnymi
  słowami (co sąd rozstrzygnął i dlaczego ma to znaczenie w tej sprawie) oraz co najmniej jedno
  dosłowne zdanie z jego uzasadnienia albo tezy. Gdy na ten sam punkt masz zdanie z uzasadnienia
  i zdanie ustawy, zacytuj uzasadnienie;
- **przepis** — przytocz dosłownie tylko zdanie, które rozstrzyga sprawę albo jest sporne między
  stronami: przesłankę, której druga strona zaprzecza, wyjątek, warunek, termin, brzmienie,
  które się zmieniło. Nie cytuj każdego powołanego przepisu: bezsporny albo porządkowy powołaj
  numerem (pole `citeAs`), bez cytatu. Dosłowne brzmienie oczywistego przepisu to wata, nie
  argument;
- **cytat nie zastępuje orzecznictwa** — w każdym spornym punkcie sprawy potrzebne jest
  orzeczenie, wyszukane tak, jak każe procedura researchu; sam przytoczony przepis tam nie
  wystarcza. Gdy dla spornego punktu orzeczenia nie znalazłeś, napisz to wprost w uwadze dla
  prawnika pod tekstem — nie zasłaniaj luki cytatami z ustawy;
- **orzeczenie, z którego nie masz tekstu do zacytowania** — pobierz przez `get_judgment` albo
  usuń z tekstu. Powołanie samej sygnatury, bez cytatu, zostaje tylko tam, gdzie orzeczenie jest
  wymienione porządkowo.

Które zdanie z orzeczenia: to, które prawnik może wkleić do pisma jako argument. Sąd formułuje
w nim regułę, wykłada przepis, wskazuje, kto i co ma wykazać, podaje przesłanki albo odnosi się
do linii orzeczniczej. Nie cytuj sentencji („oddala skargę kasacyjną"), opisu stanu faktycznego,
przebiegu postępowania ani formuł w rodzaju „Sąd zważył, co następuje" — mówią, co orzeczono,
nie dlaczego. Wystarczy jedno do trzech zdań; kilka fragmentów z jednego orzeczenia wolno, każdy
z sygnaturą tuż obok.

Wzór akapitu — nawiasy kwadratowe to miejsca do wypełnienia, nie prawdziwe powołania:

> [Podstawa bezsporna — samo powołanie z pola `citeAs`, bez cytatu.] Sporne jest [to, czemu
> druga strona zaprzecza]. Zgodnie z [przepis — pole `citeAs`] „[dosłownie zdanie, o które toczy
> się spór: przesłanka, wyjątek, warunek albo termin]". [Jedno zdanie własnymi słowami — co sąd
> rozstrzygnął w podobnym stanie faktycznym i dlaczego ma to znaczenie tutaj.] „[dosłowne zdanie
> z uzasadnienia]" ([orzeczenie — pole `citeAs`]).

Cytaty zbierz i sprawdź jednym `verify_quotes` (do 25 pozycji): każda potwierdzona pozycja niesie
gotowe powołanie w polu `plain`, tak jak `cite`. Jeden sprawdzony cytat nie kosztuje więc osobnego
wywołania.

Nie dotyczy to umów, klauzul, wzorów i krótkich zawiadomień bez wywodu prawnego: tam cytatów się
nie oczekuje, a orzeczeń w treści umowy nie cytuje się wcale.

## Granice

- Konektor zapisuje projekty. Do sądu pismo wnosi prawnik.
- Gdy narzędzie odmawia (brak zgody na sprawy, funkcja wyłączona, sprawa niedostępna), powiedz
  użytkownikowi, co odmówiło i co może zrobić — zwykle odłączyć i podłączyć konektor ponownie.
  Nie ponawiaj w pętli.
- Gdy w rozmowie nie ma narzędzi legal-ai, powiedz, że konektor nie jest podłączony. Nie zastępuj
  go pamięcią.
