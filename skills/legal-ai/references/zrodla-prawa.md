# Źródła prawa

## Które narzędzie do czego

| Potrzeba | Narzędzie | Najważniejsze argumenty |
|---|---|---|
| akt po nazwie („kodeks pracy", „ustawa o odpadach") | `find_legal_act` | `name` |
| przepis na dany temat | `search_legal_acts` | `query`; z `eliId` szuka w jednym akcie |
| bieżąca treść artykułów | `get_legal_act` | `eliId`, `articles` |
| jedna jednostka redakcyjna (ustęp, punkt, litera) | `get_provision_unit` | `eliId`, `articleRef` |
| brzmienie przepisu w dniu z przeszłości | `get_provision_as_of_date` | `eliId`, `articleRef`, `asOfDate` |
| historia zmian przepisu | `get_provision_history` | `eliId`, `articleRef` |
| orzeczenia na dany temat | `search_judgments` | `query`, `courtType` |
| pełne orzeczenie | `get_judgment` | `judgmentId` albo `caseNumber` |
| orzeczenia powiązane | `find_related_judgments` | `caseNumber`, `relationType` |
| interpretacje podatkowe | `search_tax_interpretations` | `query` |
| pełna interpretacja | `get_tax_interpretation` | `signature` |
| czy sygnatury istnieją | `validate_citations` | `caseNumbers` |
| cytat z powołaniem i linkiem do źródła | `cite` | `quote` oraz `judgmentId`/`caseNumber`, `eliId` z `articleRef` albo `signature` |
| samo sprawdzenie dosłowności | `verify_quote` | `quote` oraz `caseNumber` albo `eliId` z `articleRef` |
| dosłowność wielu cytatów naraz | `verify_quotes` | `items`: lista `{quote, judgmentId/caseNumber albo eliId+articleRef}`, do 25 |
| konwencje zapisu powołań | `get_citation_format_guide` | — |

Do bieżącego stanu prawnego służy `get_legal_act` i `search_legal_acts`. Narzędzia historyczne
(`get_provision_as_of_date`, `get_provision_history`) są do pytań o przeszłość — o to, jak przepis
brzmiał w dniu zdarzenia.

## Gdy narzędzie nie oddało treści

Baza nie jest dla każdego aktu równie kompletna. Zanim napiszesz, że przepisu nie ma, spróbuj
drugiej drogi — i dopiero gdy obie zawiodą, powiedz przy tym przepisie, że brzmienia nie udało się
odczytać.

| Co się stało | Druga droga |
|---|---|
| `get_provision_unit` oddaje `treeAvailable=false` (akt nie ma drzewa przepisów) | `get_legal_act` z całym artykułem |
| `get_legal_act` oddaje opis nowelizacji zamiast brzmienia artykułu | `search_legal_acts` z `eliId` tego aktu i zapytaniem o treść przepisu |
| artykuł z indeksem górnym (art. 205³, 235¹ k.p.c.) nie zostaje rozpoznany | `search_legal_acts` z `eliId`; w wynikach indeks stoi w nawiasie, np. 205[3] |
| `get_provision_as_of_date` oddaje pustą treść albo `isAsOfDateApplied=false` | `get_provision_history` i brzmienie z ostatniej zmiany sprzed tej daty |

## Identyfikator aktu

`eliId` ma postać wydawca/rok/pozycja, np. `DU/1964/93` to Kodeks cywilny, `EU/2016/679` to RODO.
Dostajesz go z `find_legal_act`, `search_legal_acts` albo `list_available_acts`. Jest argumentem
dla narzędzi, nie treścią dla użytkownika — w odpowiedzi i w piśmie podawaj nazwę aktu
i miejsce publikacji, nie identyfikator.

## Sądy

`courtType` w `search_judgments` przyjmuje: supreme (Sąd Najwyższy), administrative (NSA i WSA),
saos (sądy powszechne), tsue, etpcz, tk, kio, uodo, uokik, zus. Gdy pytanie dotyczy prawa pracy
albo cywilnego, zacznij od supreme; podatkowego i administracyjnego — od administrative.

## Co wolno cytować

- **Z orzeczenia:** teza (`Thesis`), fragmenty typu Thesis i FullTextChunk oraz pełny tekst
  (`FullText`). Wszystko w `LlmAnalysis` i fragmenty pozostałych typów (RatioDecidendi,
  LegalArgument, Facts i podobne) napisał model na podstawie orzeczenia — brzmią jak sąd, ale
  sądem nie są. Służą zrozumieniu, nie cytowaniu. Reguła w wyniku mówi o oznaczeniu cytowalności
  przy fragmentach; jeśli go nie widzisz, kieruj się typem fragmentu.
- **Z aktu:** tekst przepisu. Streszczenia i komentarze do przepisu nie są przepisem.
- **Z interpretacji podatkowej:** pełny tekst; wyniki wyszukiwania są streszczeniami. Zwróć uwagę
  na ostrzeżenie o statusie — interpretacja mogła zostać zmieniona albo uchylona.

Pełny tekst orzeczenia (`includeFullText`) bierz wtedy, gdy potrzebujesz konkretnego fragmentu
uzasadnienia, i dla jednego orzeczenia naraz. Uzasadnienia mają po kilkadziesiąt tysięcy znaków;
kilka naraz nie mieści się w odpowiedzi narzędzia.

## Cytat przez `cite`

`cite` dostaje fragment i jedno źródło — `judgmentId` (lepsze niż `caseNumber`, bo sygnatury
bywają wspólne dla wielu sądów), `eliId` z `articleRef` albo `signature` interpretacji — i sprawdza,
czy fragment występuje dosłownie w tekście źródłowym. Gdy tak, oddaje gotowy blok:

- `markdown` — cytat, powołanie i link do publicznej strony źródła, która otwiera się
  na podświetlonym fragmencie; wklej go do odpowiedzi bez zmian;
- `plain` — ten sam cytat z powołaniem, bez linku; do pisma;
- `citeAs` — samo powołanie, gdy cytujesz bez cudzysłowu;
- `warning` — gdy przepis został uchylony albo interpretacja jest nieaktualna; powtórz to przy cytacie.

Linku nie ma, gdy strony publiczne są w tym środowisku wyłączone albo źródło ich nie ma
(KIO, UOKiK, sądy powszechne, ZUS) — blok jest wtedy kompletny bez niego, niczego nie dopisuj.

Gdy `verified=false`: `not-verbatim` znaczy, że fragment nie jest dosłowny — skopiuj go ze źródła
na nowo (`get_judgment` z `includeFullText`, `get_legal_act`, `get_tax_interpretation`);
`not-found` — źródła nie ma w bazie, nie powołuj go; `too-short` — podaj dłuższy fragment.
Cytatu, którego `cite` nie potwierdził, w odpowiedzi nie ma.

`verify_quote` zostaje do samego sprawdzenia dosłowności bez budowania powołania. Gdy cytatów
jest więcej niż dwa, sprawdź je jednym `verify_quotes`, zamiast wołać `verify_quote` po kolei.

Zanim oprzesz się na przepisie, sprawdź, czy obowiązuje; zanim na orzeczeniu — czy linia się nie
zmieniła. Narzędzia podają jedno i drugie.

## Zapis powołań

Konwencje — pierwsze powołanie z pełną nazwą aktu i publikatorem, kolejne skrótem; kolejność
jednostek art. → § → ust. → pkt → lit.; polskie cudzysłowy; opuszczenie jako (…) — zwraca
`get_citation_format_guide`. Wywołaj go raz, zanim zaczniesz pisać tekst z powołaniami.

Każdy wynik wyszukiwania i pobrania — orzeczenie, przepis, interpretacja — niesie `citeAs`,
gotowe powołanie w tych konwencjach, a gdy strona publiczna istnieje, także `publicUrl`.
Powołanie bez cytatu kopiuj z `citeAs`; w odpowiedzi możesz zrobić z niego link na `publicUrl`,
w piśmie nie.

W treści nie umieszczaj identyfikatorów technicznych ani znaczników w rodzaju `:::judgment`.

## Gdy źródła nie ma

Powiedz to wprost. Pusty wynik wyszukiwania nie dowodzi, że przepisu albo orzeczenia nie ma —
dowodzi, że to zapytanie go nie znalazło. Spróbuj innymi słowami albo przez nazwę aktu, a jeśli
nadal nic, napisz, czego nie udało się potwierdzić w bazie. Niczego nie uzupełniaj z pamięci:
ani sygnatur, ani dat, ani brzmienia przepisów.
