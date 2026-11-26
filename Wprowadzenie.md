# Wstęp

Dla klientów budujących własny interfejs do rejestracji pacjentów stworzyliśmy dedykowany interfejs REST API o nazwie Medfile Widget API tzw. API do rejestracji online. Usługa umożliwia wyszukanie m.in. specjalisty, usługi oraz terminu. Następnie endpoint `POST /visits` umożliwia finalizację rejestracji bez wychodzenia z Państwa aplikacji.

## Podstawowe informacje

- Adres API: https://wapi.medfile.pl 
- Interaktywna dokumentacja: https://wapi.medfile.pl/docs 
- Demo całego procesu rezerwacji: https://wapi.medfile.pl/demo.html
- Autoryzacja: nagłówek `AuthorizationToken: <token>`
- Token testowy: na prośbę wysłaną na adres integracja@medfile.pl

## Demo procesu rezerwacji

Pod adresem [https://wapi.medfile.pl/demo.html](https://wapi.medfile.pl/demo.html) dostępna jest gotowa strona demonstracyjna, która krok po kroku przeprowadza przez cały proces rezerwacji z użyciem Widget API:

1. Podanie tokenu (np. testowego) i wybór usługi (`GET /services`).
2. Wybór lokalizacji (`GET /facilities`) i lekarza (`GET /users`).
3. Wybór wolnego terminu (`GET /slots`).
4. Wprowadzenie danych pacjenta i rezerwacja wizyty (`POST /visits`), w tym opcjonalnie identyfikator krajowy (`GET /document-types`), adres i dane do faktury.
5. Obsługa umówionej wizyty: potwierdzenie (`POST /visits/confirm`), anulowanie (`POST /visits/cancel`) i szczegóły (`POST /visits/details`).
6. Zapis na listę oczekujących, gdy brak pasującego terminu (`POST /waiting-list`).

Interfejs demo jest dostępny w językach: polskim, angielskim, niemieckim i ukraińskim. Wybrany język jest przekazywany do API parametrem `?locale=`, dzięki czemu komunikaty walidacji wracają w tym języku.

Każde żądanie i odpowiedź są widoczne na stronie, a kod źródłowy strony (podgląd źródła w przeglądarce) może posłużyć jako punkt wyjścia do własnej implementacji.

## Przypadki użycia

- Gdy klient chciałby pokazać na swojej stronie listę specjalistów, którzy pracują w jego placówce i wolne terminy.
- Gdy klient chciałby zaprojektować swój własny widżet wyszukiwania lekarza i wolnego terminu.
- Gdy klient chciałby zbudować swojego ChatBota lub asystenta AI i potrzebuje informacji o lekarzach i terminach.
- Gdy klient chciałby w jednym API mieć informacje o lekarzach i terminach z wielu różnych kont w aplikacji Medfile.

## Jak uzyskać dostęp do produkcyjnego API?

Proszę wysłać wniosek na adres integracja@medfile.pl.
We wniosku proszę wskazać których kont ma dotyczyć token. Następnie nasz zespół zweryfikuje Państwa wniosek i skontaktuje się w celu ustalenia szczegółów.

Po rozpatrzeniu wniosku i aktywacji usługi otrzymają Państwo dedykowany token.
