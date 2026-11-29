# system allegro – opis aplikacji

Ta strona opisuje aplikację „system allegro”, która łączy się z Allegro REST API. Adres tej strony jest podawany w nagłówku User-Agent aplikacji.

Stan na listopad 2026: aplikacja jest w budowie. Na koncie właściciela działa na razie tylko odczyt danych. Zmiany w ofertach są testowane w środowisku Allegro Sandbox.

## 1. Opis i cel aplikacji

„system allegro” to prywatne narzędzie jednego sprzedawcy Allegro. Aplikacja powstała wyłącznie na potrzeby własnego konta sprzedawcy i nie jest udostępniana innym osobom ani firmom.

Cel: utrzymywać własne oferty sprzedawcy w zgodzie z aktualną ceną zakupu, dostępnością i terminem dostawy towaru u dostawcy oraz liczyć zysk ze sprzedaży.

## 2. Zakres funkcjonalny aplikacji

W testach (Allegro Sandbox):

- odczyt własnych ofert: ceny, ilości, czasy wysyłki, parametry,
- zmiana ceny, ilości i czasu wysyłki we własnych ofertach,
- odczyt własnych zamówień,
- odczyt opłat i prowizji Allegro oraz historii płatności i zwrotów, żeby policzyć zysk,
- powiadomienia dla właściciela o wykonanych zmianach.

Planowane:

- tworzenie nowych ofert na koncie właściciela.

Czego aplikacja nie robi:

- nie wysyła wiadomości do kupujących,
- nie zmienia zamówień, nie wykonuje zwrotów wpłat,
- nie zmienia ustawień konta ani danych osobowych,
- nie obsługuje kont innych sprzedawców.

## 3. Sposób połączenia z Allegro

Aplikacja używa OAuth 2.0 w wariancie Device Flow (aplikacja bez dostępu do przeglądarki).

1. Właściciel uruchamia aplikację na swoim komputerze.
2. Aplikacja wyświetla link i kod.
3. Właściciel otwiera link w przeglądarce, loguje się na swoje konto Allegro i potwierdza dostęp.
4. Aplikacja odbiera token dostępu i zaczyna pracę.
5. Token jest odświeżany automatycznie. Gdy odświeżenie przestanie być możliwe, właściciel powtarza kroki 2–3.

## 4. Wykorzystanie Allegro API i wymagane uprawnienia

| Scope | Funkcja aplikacji | Wykorzystanie |
|---|---|---|
| `allegro:api:sale:offers:read` | Odczyt własnych ofert | Lista ofert i ich szczegóły: cena, ilość, czas wysyłki, parametry |
| `allegro:api:sale:offers:write` | Aktualizacja i tworzenie własnych ofert | Zmiana ceny, ilości i czasu wysyłki; tworzenie nowych ofert (planowane) |
| `allegro:api:sale:settings:read` | Odczyt ustawień sprzedaży | Cenniki dostawy i warunki zwrotów, potrzebne do ofert i do liczenia kosztów |
| `allegro:api:orders:read` | Odczyt własnych zamówień | Lista zamówień i ich pozycje, do statystyk sprzedaży i liczenia zysku |
| `allegro:api:billing:read` | Odczyt opłat | Prowizje i opłaty Allegro, do liczenia zysku |
| `allegro:api:payments:read` | Odczyt historii płatności | Wpłaty i zwroty, do liczenia kosztu zwrotów |
| `allegro:api:profile:read` | Odczyt danych konta | Sprawdzenie, z którym kontem aplikacja jest połączona |

Aplikacja nie korzysta z żadnych innych uprawnień.

## 5. Dostęp i bezpieczeństwo danych

- Aplikacja działa lokalnie na jednym komputerze właściciela. Nie jest usługą dostępną z internetu.
- Aplikacja obsługuje tylko jedno konto: konto właściciela.
- Client ID, Client Secret i tokeny OAuth są zapisane w lokalnym pliku ustawień. Nie trafiają do kodu programu, logów ani wiadomości.
- Dane kupujących z zamówień służą tylko do rozliczeń i statystyk sprzedaży właściciela. Nie są przekazywane innym podmiotom.
- Aplikacja ma tylko te uprawnienia, których potrzebuje (tabela w punkcie 4).
- Właściciel może w każdej chwili odłączyć aplikację w ustawieniach swojego konta Allegro.

## 6. Dane kontaktowe

Osoba odpowiedzialna: właściciel aplikacji i konta sprzedawcy.

E-mail: singg1773@gmail.com
