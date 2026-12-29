# High-Level Design: lokalna ochrona danych dla Kilo Code

> Status: szkic inicjujący projekt  
> Wersja: 0.1  
> Data: 2026-12-29  
> Decyzje technologiczne: celowo niepodjęte

## 1. Streszczenie

Celem projektu jest zbadanie i zbudowanie lokalnego narzędzia ograniczającego ujawnianie danych wrażliwych wysyłanych z Kilo Code do zewnętrznych modeli AI. Narzędzie ma wykrywać potencjalne dane osobowe i inne poufne wartości w żądaniach, zastępować je lokalnymi reprezentacjami zachowującymi potrzebny kontekst, a następnie przywracać oryginalne wartości w odpowiedziach wracających na komputer użytkownika.

Użytkownik ma móc normalnie pracować z agentem programistycznym. Ochrona powinna działać automatycznie, a jej działanie pozostawać audytowalne w lokalnym dashboardzie. Zakres ochrony, sposób integracji, model zagrożeń i technologia zostaną ustalone w kolejnych etapach. Ten dokument utrwala wizję oraz wymagania wysokiego poziomu, a nie zatwierdza implementację.

## 2. Problem i kontekst

Podczas pracy z agentem kodującym do dostawcy modelu mogą trafiać prompty, fragmenty repozytorium, wyniki narzędzi i inny kontekst. Mogą one zawierać PII, sekrety lub informacje poufne. Użytkownik chce ograniczyć takie ujawnienia i zachować kontrolę nad tym, co opuszcza jego komputer.

Projekt zakłada lokalne działanie komponentu ochronnego na granicy pomiędzy Kilo Code a usługą modelu. Nie zakłada się jeszcze, czy granicę tę da się niezawodnie kontrolować przez rozszerzenie, hooki, lokalny proxy, integrację z klientem czy kombinację tych mechanizmów. Sam „skill” uruchamiany przez agenta nie jest na tym etapie uznawany za gwarantowany punkt egzekwowania polityki.

## 3. Wizja i cele

- Zmniejszać ilość rzeczywistych danych wrażliwych przekazywanych do modeli zewnętrznych.
- Działać lokalnie i nie wysyłać do usługi ochronnej oryginalnych wartości ani mapowań tokenów.
- Wykrywać wartości wrażliwe za pomocą konfigurowalnych źródeł, w tym lokalnych danych referencyjnych, reguł i ewentualnego lokalnego modelu.
- Zastępować wykryte wartości tokenami lub innymi reprezentacjami, zachowując relacje i użyteczność kontekstu w zakresie wymaganym przez zadanie.
- Przywracać oryginalne wartości w odpowiedziach przed ich pokazaniem użytkownikowi lub użyciem lokalnie.
- Zapewniać lokalny audyt: co zostało sprawdzone, jaka kategoria danych została zamieniona, w jakim przepływie oraz jaki był wynik operacji.
- Zachować istniejące funkcje Kilo Code i ograniczyć tarcie w codziennej pracy.
- Rozwijać rozwiązanie iteracyjnie, z jawnymi decyzjami architektonicznymi, kontrolą zmian i regularnymi przeglądami.

## 4. Poza zakresem tego szkicu

- Wybór języka, bibliotek, bazy danych, lokalnego modelu, dostawcy modelu lub mechanizmu proxy.
- Gwarancja wykrycia wszystkich form PII albo pełnej anonimizacji.
- Gwarancja, że dostawca modelu nie przechowuje lub nie wykorzystuje danych; to wymaga odrębnej weryfikacji umów, polityk i konfiguracji dostawcy.
- Centralny serwis, synchronizacja mapowań z chmurą lub współdzielenie danych pomiędzy urządzeniami.
- Ochrona wszystkich aplikacji i całego ruchu sieciowego komputera. Pierwszym rozważanym kontekstem jest Kilo Code.
- Pełne rozwiązanie problemów prawnych lub uzyskanie certyfikacji zgodności.

## 5. Interesariusze i aktorzy

- Użytkownik lokalny: konfiguruje politykę, korzysta z Kilo Code i przegląda audyt.
- Kilo Code: agent programistyczny inicjujący żądania i prezentujący odpowiedzi.
- Dostawca modelu: zewnętrzna usługa przetwarzająca żądania po stronie chmury.
- Komponent ochronny: lokalny element przechwytujący, analizujący, transformujący i odtwarzający dane.
- Źródła lokalne: opcjonalne bazy, pliki, repozytoria lub inne zbiory wykorzystywane do wykrywania danych wrażliwych.
- Lokalny dashboard: prezentuje konfigurację i zredagowany dziennik operacji.

## 6. Konceptualny przepływ danych

Poniższy przepływ opisuje intencję, a nie potwierdzoną architekturę ani kolejność wywołań Kilo Code.

1. Kilo Code przygotowuje żądanie do modelu, potencjalnie wraz z kontekstem z repozytorium i wynikami narzędzi.
2. Lokalna warstwa ochronna przechwytuje żądanie przed przekroczeniem granicy zaufania.
3. Warstwa sprawdza żądanie pod kątem wartości wrażliwych, korzystając z uzgodnionych lokalnych źródeł, reguł i ewentualnych modeli.
4. Wykryte wartości są zastępowane tokenami lub reprezentacjami, a ich mapowania pozostają lokalne.
5. Zredagowane żądanie jest przekazywane do dostawcy modelu.
6. Odpowiedź jest przechwytywana lokalnie i sprawdzana pod kątem tokenów oraz innych polityk.
7. Poprawnie rozpoznane tokeny są przywracane do pierwotnych wartości w zakresie dozwolonym przez politykę.
8. Odpowiedź trafia do Kilo Code/użytkownika, a zredagowane metadane o operacji są zapisywane w lokalnym audycie.

Przepływ obejmuje także żądania ponawiane, odpowiedzi strumieniowane, wywołania narzędzi, błędy oraz inne kanały danych, jeśli okażą się częścią rzeczywistej integracji. Ich pokrycie musi zostać zweryfikowane, nie założone.

## 7. Wymagania wysokiego poziomu

### 7.1 Funkcjonalne

- Przechwycić i ocenić każdy objęty ochroną wychodzący przepływ przed wysłaniem danych do dostawcy.
- Wykrywać co najmniej konfigurowalne kategorie danych wrażliwych; konkretna taksonomia pozostaje do ustalenia.
- Obsługiwać wykrywanie oparte o lokalne dane referencyjne oraz możliwość dodania innych detektorów.
- Zachowywać spójność zastąpień dla tego samego obiektu w obrębie uzgodnionego zakresu, tak by relacje istotne dla zadania nie ginęły.
- Nie ujawniać dostawcy oryginalnych wartości, lokalnych mapowań ani metadanych umożliwiających ich odtworzenie.
- Odwracać zastąpienia w odpowiedziach tylko wtedy, gdy token jest rozpoznany i polityka zezwala na przywrócenie.
- Obsługiwać tryby polityki, co najmniej automatyczną ochronę i możliwość zrozumienia/zmiany zachowania przez użytkownika. Dokładny zestaw trybów jest otwarty.
- Udostępniać lokalny dziennik operacji bez domyślnego zapisywania jawnych wartości wrażliwych.
- Umożliwiać wgląd w status ochrony, awarie i zakres przechwyconego ruchu.

### 7.2 Niefunkcjonalne

- Prywatność lokalna: mapowania, dane źródłowe i wrażliwe treści pozostają na urządzeniu.
- Bezpieczeństwo: minimalizacja uprawnień i czasu przechowywania, ochrona lokalnego magazynu mapowań oraz bezpieczna obsługa awarii.
- Niezawodność: niedostępność detektora lub warstwy ochronnej nie może po cichu skutkować wysłaniem niezweryfikowanego żądania; polityka awaryjna wymaga jawnej decyzji.
- Kompletność: interfejs integracyjny powinien dawać sposób wykazania, które żądania zostały objęte ochroną, a które ominęły warstwę.
- Użyteczność: normalna praca z agentem pozostaje możliwie bezobsługowa, z widocznym statusem i możliwością audytu.
- Wydajność: koszt skanowania, lokalnego wnioskowania i transformacji powinien być mierzalny oraz akceptowalny dla interaktywnej pracy.
- Utrzymywalność: małe, testowalne komponenty, jawne granice odpowiedzialności, dokumentowane decyzje i przeglądy zmian.
- Przenośność: docelowe systemy operacyjne i ograniczenia środowiska pozostają do zbadania.

## 8. Zaufanie, prywatność i zagrożenia do analizy

- Zaufana domena: komputer użytkownika oraz lokalne komponenty i magazyny ochronne, z zastrzeżeniem ryzyk kompromitacji hosta.
- Niezaufana domena: usługa modelu i sieć poza urządzeniem. Należy uwzględnić także logowanie dostawcy, retencję, telemetrię i podwykonawców.
- Tokeny nie są automatycznie anonimowe. Przewidywalne tokeny, mała przestrzeń wartości lub zachowane relacje mogą ujawniać informacje.
- Błędne dopasowanie lub pominięcie detektora może ujawnić dane; nadmierne dopasowanie może zepsuć kod, składnię lub znaczenie zadania.
- Logi, zrzuty błędów, cache, telemetryka i diagnostyka mogą stać się alternatywnym kanałem wycieku.
- Błędne przywrócenie tokenu może wprowadzić nieprawidłowe dane albo ujawnić je w niewłaściwym miejscu odpowiedzi.
- Kontekstualne relacje zastąpień mogą umożliwić reidentyfikację lub ujawnić strukturę danych, nawet gdy wartości zostały ukryte.
- Inspekcja HTTPS przez proxy może wymagać ingerencji w zaufanie certyfikatów, zwiększać powierzchnię ataku i kolidować z innymi narzędziami.
- Rozszerzenie/agenta może nie kontrolować wszystkich kanałów, np. streaming, retry, tool calls, MCP, załączniki czy ruch innego procesu.
- Lokalny model może przesyłać telemetrię, pobierać dane lub nie być w pełni offline; jego zachowanie i pochodzenie wymagają weryfikacji.

Przed implementacją należy zdefiniować przeciwnika, aktywa, granice zaufania, scenariusze nadużyć i akceptowany poziom ryzyka. Produkt nie powinien obiecywać „pełnej anonimizacji” bez mierzalnych podstaw.

## 9. Audyt i dashboard

Dashboard ma służyć do lokalnego wglądu i kontroli, a nie być źródłem prawdy o tym, czego dostawca używa do trenowania modeli. Co najmniej należy rozważyć prezentowanie:

- czasu, rodzaju przepływu i statusu ochrony;
- kategorii wykrytych danych i liczby zastąpień, bez jawnych wartości domyślnie;
- wyniku operacji: przekazano po transformacji, zablokowano, pominięto lub wystąpił błąd;
- wersji polityki/detektorów i informacji o zakresie pokrycia;
- lokalnej konfiguracji retencji oraz możliwości usunięcia logów i mapowań.

Dokładny poziom szczegółowości, retencja, uwierzytelnienie lokalnego UI i możliwość podglądu oryginalnych wartości pozostają otwarte. Domyślnie logi powinny unikać treści promptów, odpowiedzi i oryginalnych PII.

## 10. Założenia i ograniczenia

- Pierwszym klientem/integracją jest Kilo Code.
- Główne przetwarzanie ochronne ma zachodzić na komputerze użytkownika.
- Dla zachowania relacji mogą być potrzebne lokalne, odwracalne mapowania, lecz ich format, zakres i trwałość nie są ustalone.
- Automatyzacja nie może oznaczać braku możliwości inspekcji: użytkownik powinien móc zobaczyć status oraz historię działań.
- Nie przyjęto jeszcze żadnych twierdzeń o warunkach retencji lub trenowania u konkretnego dostawcy modelu.
- Katalog projektu jest obecnie pusty; nie istnieje jeszcze repozytorium ani ustalone konwencje implementacyjne.

## 11. Otwarte decyzje

- Jaki jest dokładny zakres danych chronionych: PII, sekrety, dane firmowe, dane z wybranych tabel czy wszystkie powyższe?
- Jakie lokalne źródła danych są dostępne i jak ograniczyć ich ekspozycję, indeksowanie oraz retencję?
- Jakie właściwości ma zachować substytut: typ, format, długość, semantykę, relacje kluczy, spójność między promptami?
- Czy mapowania są sesyjne, projektowe, trwałe czy ograniczone do pojedynczego żądania?
- Jakie są wymagania wobec odpowiedzi strumieniowanych, kodu, binarnych/załączonych danych i tool calls?
- Jak można wiarygodnie przechwycić wszystkie żądania Kilo Code przed wyjściem do sieci i wykazać brak obejścia?
- Czy należy użyć rozszerzenia/hooka Kilo Code, proxy, lokalnego brokera API czy innej integracji?
- Czy detekcja ma być deterministyczna, oparta o mały model lokalny, hybrydowa? Jak zweryfikować model bez wysyłania wrażliwego kontekstu?
- Jaka jest polityka przy niepewnym wyniku, niedostępności modelu lokalnego, awarii proxy lub nieznanym tokenie?
- Jakie logi są konieczne, jak są chronione i jak długo przechowywane?
- Jakie systemy operacyjne i dostawcy modeli będą wspierani w pierwszej wersji?
- Jak zdefiniować mierzalne kryteria skuteczności, opóźnienia, użyteczności i akceptowalnego ryzyka?

## 12. Proponowany tok prac architektonicznych

Projekt będzie rozwijany iteracyjnie z wykorzystaniem TOGAF ADM jako punktu odniesienia, a nie jako założenia, że każda faza musi być realizowana w pełnej, korporacyjnej skali. Kolejność i artefakty można dostosować do projektu lokalnego.

1. **Preliminary:** ustalić zasady pracy, zakres architektury, interesariuszy, słownik i sposób zarządzania decyzjami.
2. **Architecture Vision:** zatwierdzić problem, cele, granice, mierniki sukcesu i scenariusze użycia.
3. **Business Architecture:** opisać użytkowników, procesy, wymagania, ryzyka i wartość.
4. **Information Systems Architectures:** zaprojektować przepływy danych, detekcję, tokenizację, mapowania, przywracanie i audyt.
5. **Technology Architecture:** dopiero po zebraniu wymagań porównać możliwe integracje i technologie.
6. **Opportunities & Solutions:** zestawić warianty, luki, zależności, ryzyka i docelowe przyrosty.
7. **Migration Planning:** zaplanować prototypy, MVP, testy i przejście do kolejnych zakresów.
8. **Implementation Governance:** ustalić kryteria przeglądu zmian, jakości, bezpieczeństwa i zgodności implementacji.
9. **Architecture Change Management:** okresowo weryfikować założenia i aktualizować decyzje wraz ze zmianą Kilo Code, dostawców i wymagań.
10. **Requirements Management:** utrzymywać wymagania, ich priorytety, powiązania z decyzjami i kryteriami testowymi przez cały cykl.

Następnym planowanym etapem po uzgodnieniu wizji jest przegląd istniejących rozwiązań, bibliotek, projektów open source i firm zajmujących się ochroną danych w interakcjach z LLM. Wyniki powinny wskazywać źródła, datę weryfikacji, rzeczywiste mechanizmy i ograniczenia, a nie opierać się wyłącznie na deklaracjach marketingowych.

## 13. Kryteria gotowości do dalszego projektowania

Przed wyborem technologii należy uzgodnić:

- zakres ochrony oraz aktywa i kategorie danych;
- priorytetowe scenariusze użycia i mierniki sukcesu;
- model zagrożeń i oczekiwaną politykę awaryjną;
- wymagany zakres przechwytywania Kilo Code oraz sposób dowodzenia pokrycia;
- wymagane właściwości tokenów/mapowań i politykę ich retencji;
- minimalne wymagania audytu, testów i zgodności.
