# Pismo w sprawie

## Zanim zaczniesz pisać

- `get_case` z `section=filings`: jakie pisma sprawa już ma, w jakim statusie i kiedy powstały.
  Projekt tego samego pisma oznacza pytanie do użytkownika: poprawiamy czy piszemy nowe.
- Strona, którą reprezentuje kancelaria. Jeśli karta sprawy jej nie podaje, a pytanie też nie —
  zapytaj. Pismo napisane dla niewłaściwej strony jest gorsze niż brak pisma.
- Czego nie ma w aktach. Pismo może powoływać tylko dowody, które istnieją; o brakujące wnosi się
  w piśmie (wniosek o zobowiązanie do złożenia dokumentu), a nie opisuje się ich treści.

## Układ

Oznaczenie sądu i stron → tytuł pisma → żądania i wnioski → uzasadnienie (najpierw stan faktyczny,
potem prawny) → dowody → załączniki. Każdy wniosek dowodowy wiąż z faktem, który ma wykazać.
Miejsca, których nie znasz (numer paragrafu umowy, data zarządzenia), zostaw jako `[__]` i wymień
je pod pismem — nie wypełniaj domysłem.

## Cytaty w piśmie

Cytat z przepisu, orzeczenia albo interpretacji wstawiaj przez `cite` i bierz z wyniku pole
`plain` — cytat z powołaniem, bez linku. Pola `markdown` i `publicUrl` są dla odpowiedzi w czacie;
w dokumencie DOCX link nie ma czego robić, a sąd czyta papier. Powołanie bez cytatu kopiuj
z `citeAs`. Cytatów z akt sprawy `cite` nie zna — te porównuj z tekstem z `get_case_document`.

## Weryfikacja powołań

`verify_document_citations` przyjmuje cały tekst w polu `text` i oddaje trzy listy:

| Lista | Co sprawdza | Kiedy poprawić |
|---|---|---|
| `actCitations` | czy przepis istnieje i czy obowiązuje | `found=false` albo `inForce=false` |
| `judgmentCitations` | czy sygnatura jest w bazie | `found=false` |
| `quotes` | czy cytat w cudzysłowie jest dosłowny | `verified=false`; powód `not-verbatim` albo `no-source` |

Narzędzie zna akty i orzeczenia z bazy. Akt sprawy nie zna, więc trzy wyniki nie są błędami pisma:

- **Sygnatura Twojej sprawy** na liście orzeczeń z `found=false`. To sygnatura akt, nie orzeczenie —
  zostaw ją.
- **Cytat z dokumentu sprawy** (zeznanie, umowa, pismo strony) z powodem `no-source`. Porównaj go
  z tekstem z `get_case_document` i zostaw dosłowny. Nie przerabiaj go na parafrazę po to, żeby
  lista była pusta: w piśmie procesowym dosłowne słowa świadka są warte więcej niż ich omówienie.
- **Drugi cytat z tego samego orzeczenia**. Jedno powołanie sygnatury zakotwicza jeden cytat —
  najbliższy, w promieniu 300 znaków. Przy każdym kolejnym cytacie powtórz sygnaturę tuż przed nim
  albo tuż po nim.

Narzędzie sprawdza tylko powołania, które rozpoznało. Brak pozycji na liście nie jest
potwierdzeniem — jeśli Twojego przepisu tam nie ma, sprawdź go osobno.

Jedna weryfikacja gotowego tekstu wystarcza. Drugą rób tylko wtedy, gdy po pierwszej zmieniłeś
powołania.

## Zapis

1. Pełny tekst pisma w rozmowie — cały, nie streszczenie i nie sam plan.
2. `generate_document` z `title` i `content` (markdown). Treść trafia do dokumentu dosłownie.
   Wynik: `documentId` i `downloadUrl`. Link do pliku DOCX podaj użytkownikowi na ekranie
   i powiedz, że jest ważny kwadrans; plik zostaje w aplikacji, w zakładce pism sprawy.
3. `create_court_filing` z `caseId`, `generatedDocumentId` (czyli `documentId` z kroku 2) i `kind`.
   Wynik: projekt w zakładce pism sprawy. Wywołanie powtórzone dla tego samego dokumentu zwraca
   to samo pismo.
4. `save_case_turn` z `kind=filings` i `documentIds` zawierającym `documentId` z kroku 2.
   `assistantMessage` to pełna odpowiedź razem z tekstem pisma, ale bez `downloadUrl` — prawnik
   otworzy zapis jutro, a link będzie już martwy.

Jeśli odpowiedź przekracza 100 tys. znaków, zapis rundy zostanie odrzucony w całości. Powiedz to
użytkownikowi; nie skracaj po cichu.

## Rodzaj pisma

Tabela jest pełna. Opis narzędzia podaje tylko kilka przykładów, a przyjmowane są wszystkie
poniższe wartości.

| `kind` | Pismo |
|---|---|
| `Lawsuit` | pozew |
| `LawsuitResponse` | odpowiedź na pozew |
| `Reply` | replika |
| `Rejoinder` | duplika |
| `ProceduralMotion` | wniosek procesowy |
| `EvidenceMotion` | wniosek dowodowy |
| `SecurityMotion` | wniosek o zabezpieczenie |
| `EnforcementMotion` | wniosek egzekucyjny |
| `CivilAppeal` | apelacja cywilna, pracownicza, rodzinna |
| `Interlocutory` | zażalenie |
| `CassationComplaint` | skarga kasacyjna |
| `ConstitutionalComplaint` | skarga konstytucyjna |
| `CriminalIndictment` | akt oskarżenia |
| `CriminalAppeal` | apelacja karna |
| `PrivateProsecution` | subsydiarny akt oskarżenia |
| `Statement` | pismo procesowe ogólne, w tym pismo przygotowawcze |
| `WitnessRequest` | wniosek o przesłuchanie świadka |
| `GeneralLetter` | pismo ogólne |
| `Other` | inne |

## Szablon kancelarii

Gdy użytkownik chce pismo na firmówce: `list_document_templates` zwraca `templateId` i pola
(`placeholders`). Treść dla `generate_document` zapisz wtedy jako bloki `**nazwa_pola:** wartość`,
po jednym na pole, i podaj `templateId`. Pola, którego nie umiesz wypełnić, nie zostawiaj pustego —
pomiń je. Przy mniej niż połowie wypełnionych pól dokument zostanie odrzucony.

## Poprawki

Użytkownik prosi o zmianę w piśmie: pokaż poprawiony tekst w rozmowie i zapisz rundę. Nowego
dokumentu i nowego pisma nie twórz, dopóki nie poprosi o zapisanie nowej wersji —
`generate_document` za każdym razem zakłada kolejny dokument, a konektor nie potrafi podmienić
treści istniejącego pisma. Gdy poprosi, zapisz nową wersję i powiedz, że poprzednia została
w sprawie jako osobny projekt.

## Czego konektor nie robi

Nie wnosi pisma do sądu i nie zmienia jego statusu. Projekt czeka w aplikacji na prawnika.
