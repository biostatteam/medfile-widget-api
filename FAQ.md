# FAQ

## Czy dane w API są cachowane?

Nie, dane o terminach i lekarzach zwracane są w czasie rzeczywistym z uwzględnieniem wszystkich zmian i nowych wizyt.

## Czy można zlecić oprogramowanie indywidualnego widżetu rejestracji w Medfile?

Tak, nasz zespół jest gotowy na przygotowanie indywidualnego widżetu rejestracji na zamówienie w technologiach takich jak VueJs lub ReactJS na podstawie ustalonego projektu graficznego i specyfikacji dostarczonej przez klienta.

## Ile czasu można testować rozwiązanie za darmo?

Testowanie API możliwe jest przez 90 dni za darmo.

## Nie chcę używać formularza Medfile do umawiania wizyt pacjentów, jakie są inne możliwości?

Wizytę można zarejestrować bezpośrednio w Medfile Widget API przez endpoint `POST /visits`. Opis parametrów i odpowiedzi znajduje się w [interaktywnej dokumentacji](https://wapi.medfile.pl/docs#/).

## Chcę nie tylko umówić wizytę, ale też mieć możliwość przeniesienia lub anulowania wizyty pacjenta.

Widget API umożliwia anulowanie wizyty (`POST /visits/cancel`), szczegóły w [interaktywnej dokumentacji](https://wapi.medfile.pl/docs#/). Nie umożliwia natomiast przenoszenia wizyt. Aby mieć możliwość pełnego zarządzania kalendarzem oraz pacjentami mogą Państwo skorzystać z naszego dodatkowego interfejsu Medfile API (FHIR). 

Dokumentacja Medfile API (FHIR): w budowie