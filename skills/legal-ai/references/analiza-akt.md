# Analiza akt — szczegóły do siedmiu kroków

Analizę prowadzisz Ty, w tej rozmowie. legal-ai niczego tu nie przetwarza i nie pobiera kredytów;
przyjmuje to, co zapiszesz, i sprawdza każdy cytat z tekstem dokumentu. Numery kroków są te same
co w `SKILL.md`.

## Do kroku 1 — postęp

`get_case_extraction_progress` oddaje listę dokumentów ze stanem. Pomiń te z
`analyzedInApplication=true` (przeanalizowała je aplikacja) i te z `draftedInCase=true`
(projekty pism kancelarii). Zacznij od `nextDocumentId`.

## Do kroku 2 — czytanie

- Skan (`needsPages=true`): jedno wywołanie `get_case_document` z `mode=pages` oddaje 1–3 strony;
  kolejne bierz od `nextPage`, aż będzie puste. Transkrypt zapisz, zanim zaczniesz analizować:
  cytaty sprawdzane są z zapisanym tekstem.
- Dokument z tekstem: zacznij od `coveredUpToOffset`, kolejna porcja od `nextOffset`.

## Do kroku 3 — rekordy

Osobne wywołanie `save_case_records` na każdy rodzaj, do 100 rekordów naraz.

Wspólne dla encji, zdarzeń i sprzeczności: `clientRecordId` (Twój stały identyfikator, np.
`ent-pozew-3`), `documentId` dokumentu z tej sprawy i `sourceQuote` — dosłowny cytat, co najmniej
20 znaków. Poprawiony rekord zapisz z tym samym `clientRecordId`: zostanie zaktualizowany,
nie zdublowany.

| Rodzaj | Pola wymagane | Pola opcjonalne |
|---|---|---|
| `kind=page_text` | `documentId`, `pageNumber`, `text` | — |
| `kind=entities` | `entityType`, `value`, `sourceQuote` | `role`, `location` |
| `kind=timeline` | `date` (yyyy-MM-dd), `title`, `sourceQuote` | `endDate`, `eventType`, `description`, `importance` 1–5 |
| `kind=inconsistencies` | `documentBId`, `quoteFromB`, `inconsistencyType`, `description`, `sourceQuote` | `severity` 1–5 |
| `kind=summary` | `documentId`, `summary` | — |
| `kind=case_summary` | `summary`; dokładnie jeden rekord, bez `documentId` i bez cytatu | — |

**`entityType`:** Person, Organization, Date, MonetaryAmount, Location, LegalProvision,
CaseCitation, Event, Evidence, DocumentReference.

**`eventType`:** Hearing, Filing, CourtDecision, Deadline, Contract, Transaction, Incident,
Communication, ProceduralEvent, Testimony, Decision, FactualEvent, Other.

**`inconsistencyType`:** DateContradiction, FactualContradiction, TestimonyContradiction,
NumericalDiscrepancy, TimelineInconsistency, DescriptionMismatch, InformationGap,
LegalArgumentConflict, Other.

Sprzeczność zapisuj tylko między dokumentami: `sourceQuote` pochodzi z dokumentu A (`documentId`),
`quoteFromB` z dokumentu B. Dokument, który niczemu nie przeczy, nie ma sprzeczności — i tak ma być.

### Pokrycie

`coverage` to lista obiektów z czterema polami: `documentId`, `coveredUpToOffset`,
`coveredUpToPage` i `complete`. Podaj wszystkie cztery; to z dwóch pól „dokąd", które nie dotyczy
dokumentu, ustaw na `null` (dla skanu puste jest `coveredUpToOffset`, dla dokumentu z tekstem
`coveredUpToPage`). Postęp idzie tylko do przodu. `complete=true` dawaj wtedy, gdy dokument
przeczytałeś do końca — aplikacja pokaże go jako przeczytany.

### Cytat

Cytat musi występować w dokumencie litera w literę. Dopasowanie wybacza wielkość liter, wszystkie
białe znaki (także twardą spację i złamanie wiersza w środku zdania) oraz myślnik przeniesienia
w środku wyrazu. Niczego więcej: literówka, inny cudzysłów, zmieniony przecinek, odmieniony wyraz
albo parafraza kończą się odmową. Nie poprawiaj literówek ze skanu — przepisz, jak stoi.

Znaczniki anonimizacji (np. `<PERSON_12>`) przepisuj dokładnie tak, jak stoją w tekście.
Nie wymyślaj własnych.

### Odmowy

Odmowa dotyczy pojedynczego rekordu; pozostałe z tej samej paczki są zapisane. Wynik podaje
`rejected` z kluczem rekordu, kodem i szczegółem. Odrzucony rekord popraw i zapisz ponownie
z tym samym `clientRecordId`.

| Kod | Co znaczy | Co zrobić |
|---|---|---|
| `QUOTE_NOT_FOUND` | cytatu nie ma dosłownie w dokumencie | skopiuj fragment z `get_case_document`, nie z pamięci |
| `QUOTE_TOO_SHORT` | cytat krótszy niż 20 znaków | weź dłuższy fragment tego samego zdania |
| `DOCUMENT_NOT_IN_CASE` | `documentId` albo `documentBId` spoza tej sprawy | weź identyfikator z `get_case` z `section=documents` |
| `INVALID_RECORD` | brak pola albo wartość spoza listy; szczegół wymienia pole i dozwolone wartości | popraw wskazane pole |
| `PLACEHOLDER_FABRICATED` | znacznik anonimizacji, którego dokument nie zawiera | przepisz znacznik z tekstu |
| `DOCUMENT_HAS_TEXT` | `kind=page_text` dla dokumentu, który ma już tekst | czytaj go w trybie tekstowym |
| `ANALYZED_IN_APPLICATION` | streszczenie, podsumowanie albo strategia pochodzi z analizy w aplikacji | zostaw; powiedz użytkownikowi, że nie nadpisujesz |
| `COVERAGE_OUT_OF_RANGE` | pokrycie poza długością dokumentu | podaj rzeczywisty koniec |
| `TOO_MANY_RECORDS` | ponad 100 rekordów w wywołaniu | podziel na paczki |

## Do kroku 4 — lista braków

`notSavedYet` wymienia dokumenty, dla których brakuje encji, zdarzeń albo streszczenia.
Sprzeczności na niej nie ma, bo ich brak bywa prawdziwym ustaleniem. Zanim uznasz analizę
za skończoną, porównaj dokumenty między sobą: daty, kwoty, opis tych samych zdarzeń.

## Do kroku 5 — podsumowanie sprawy i strategia

Podsumowanie sprawy zapisz zawsze. Strategia (`save_case_strategy`) wymaga wiedzy, którą stronę
reprezentuje kancelaria. Narzędzie postępu przypomni o niej, gdy jej nie ma — ale jeśli karta
sprawy nie podaje strony, zapytaj użytkownika w odpowiedzi i zapisz strategię dopiero po tym,
jak odpowie. Strategia napisana dla niewłaściwej strony szkodzi bardziej niż jej brak.

`save_case_strategy` przyjmuje ocenę (`assessment.overallAssessment` jest wymagane), mocne i słabe
strony oraz rekomendacje. Każda mocna i słaba strona wskazuje `documentId` i dosłowny `quote`
z tego dokumentu. Ocena i rekomendacje to Twój wniosek, bez cytatu.

## Do kroków 6 i 7 — odpowiedź i runda

W odpowiedzi powiedz, co zapisałeś i gdzie prawnik to znajdzie: transkrypty w dokumencie, encje
w zakładce Podmioty, zdarzenia na Osi czasu, sprzeczności w Niespójnościach, podsumowanie
w Podsumowaniu. Rundę zapisz na samym końcu, po wszystkich zapisach do akt.
