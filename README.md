# Legal AI – polskie prawo

AI dla prawników w Claude: polskie prawo, podatki i sprawy kancelarii w jednej wtyczce. Łączy Claude
z bazą polskiego prawa Legal AI i z kontem kancelarii w Legal AI: Claude sam sięga po przepis,
orzeczenie albo interpretację podatkową, cytuje je dosłownie i zapisuje wynik pracy w sprawie.

## Co zmienia w odpowiedziach

W teście na ślepo z 11 grudnia 2026 r. Claude dostał 16 zadań pisarskich (pozwy, apelacje, opinie,
wezwania) — z wtyczką i bez niej. Z wtyczką napisał lepsze pismo w 15 z 16 zadań (średnia ocena 4,94
wobec 3,81 w skali 1–5), z mniejszą liczbą poważnych błędów (3 wobec 6), bez ani jednego błędnego
powołania na 270 sprawdzonych i z dosłownymi cytatami przepisów i orzeczeń (222 wobec 4). Wyniki
i metoda: https://legal-ai.pl/landing/test-wtyczki-ai-prawo.html

## Dla kogo

Dla adwokatów, radców prawnych, doradców podatkowych, prawników firmowych i aplikantów — dla każdego
prawnika i każdej kancelarii, która chce pracować ze sztuczną inteligencją na sprawdzonych źródłach
prawa, a nie na pamięci modelu. Polski LegalTech z cytatem i linkiem do źródła przy każdej odpowiedzi.

## Co potrafi

- **Przepisy.** Polskie ustawy, kodeksy i rozporządzenia oraz akty unijne w tekstach jednolitych,
  ze statusem obowiązywania. Brzmienie przepisu na wskazany dzień, historia zmian i ostatnie
  nowelizacje.
- **Orzeczenia.** Orzecznictwo Sądu Najwyższego, sądów administracyjnych i powszechnych, TSUE,
  ETPCz, Trybunału Konstytucyjnego, KIO, UODO i UOKiK.
- **Podatki.** Prawo podatkowe i interpretacje podatkowe: podatek VAT, PIT, CIT, PCC, akcyza,
  ordynacja podatkowa.
- **Sprawdzone cytaty.** Każdy cytat jest porównywany słowo w słowo ze źródłem i wraca z linkiem
  do właściwego fragmentu. Sygnatury i powołania w piśmie są sprawdzane w bazie, zanim pismo
  trafi do sądu.
- **Sprawy kancelarii.** Akta sprawy, oś czasu, strony, świadkowie i sprzeczności w zeznaniach.
  Analiza akt i projekty pism procesowych zapisują się w sprawie, gdzie widzi je cały zespół.
- **Umowy i dokumenty.** Pismo albo umowa w formacie DOCX na papierze firmowym kancelarii,
  porównanie dwóch wersji umowy, klauzule umowne oparte na aktualnym przepisie.

## Przykładowe pytania

- „Jaki jest termin przedawnienia roszczeń z umowy o dzieło? Podaj przepis i zacytuj go dosłownie.”
- „Znajdź orzeczenia Sądu Najwyższego o miarkowaniu rażąco wygórowanej kary umownej.”
- „Jak organy podatkowe traktują koszty samochodu w leasingu operacyjnym? Pokaż interpretacje.”
- „Otwórz sprawę XVI GC 412/25 i wypisz sprzeczności między pozwem a odpowiedzią na pozew.”
- „Sprawdź powołania i cytaty w tym piśmie — czy wszystkie przepisy i sygnatury istnieją.”

## Co jest w paczce

- konektor Legal AI (zdalny serwer MCP `https://legal-ai.pl/api/mcp`, logowanie kontem Legal AI),
- umiejętność `legal-ai`, która mówi Claude, w jakiej kolejności korzystać z narzędzi, jak cytować
  i co zapisać w aktach sprawy. Włącza się sama przy pytaniu o polskie prawo, sprawę lub pismo.

## Wymagania

Konto Legal AI z planem obejmującym konektor Claude: <https://legal-ai.pl/landing/cennik>.
Instrukcja podłączenia krok po kroku: <https://legal-ai.pl/landing/polaczenie-z-claude>.

## Kredyty API z planu Claude

W planach Claude Max, Ultra i Team Anthropic przyznaje co miesiąc kredyty na Claude API
(plan Pro ich nie ma). Możesz je wykorzystać także w aplikacji Legal AI: administrator
organizacji wkleja klucz API z Claude Console w *Moja organizacja* → *Własny klucz API Anthropic*,
a modele Claude w aplikacji są rozliczane z konta Anthropic, nie z salda Legal AI.
Opis krok po kroku: <https://legal-ai.pl/landing/polaczenie-z-claude>.

Źródła i interfejs są po polsku i dotyczą prawa polskiego oraz unijnego. Wtyczka przygotowuje
projekty i wyniki badania źródeł do oceny prawnika; niczego nie składa w sądzie i nie zastępuje
porady prawnej.

## In English

Legal AI connects Claude to Polish primary legal sources — statutes, court judgments and tax
interpretations — with quotations verified word for word against the source, and to a law firm's
cases, case files and court-filing drafts in Legal AI. The bundle holds the Legal AI connector
(remote MCP server with OAuth sign-in) and the `legal-ai` skill. A Legal AI account is required.
Sources and interface are in Polish.

## Kontakt

Legal AI sp. z o.o. — <https://legal-ai.pl> — kontakt@legal-ai.pl
