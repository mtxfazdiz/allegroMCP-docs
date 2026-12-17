# LombMixMCP

LombMix używa tej aplikacji do testowania odczytu danych sprzedażowych przez oficjalne API Allegro. Aplikacja służy wyłącznie do wewnętrznego użytku firmy.

## Co sprawdzamy

W środowisku Allegro Sandbox możemy sprawdzić cenę i dostępność oferty, status zamówienia oraz opłaty naliczone przez Allegro. W trybie demonstracyjnym aplikacja korzysta z przykładowych danych i nie łączy się z Allegro.

## Uprawnienia i dane

Właściciel konta testowego udziela dostępu w Allegro. Aplikacja prosi o cztery uprawnienia do odczytu.

* Dane konta `allegro:api:profile:read`
* Oferty `allegro:api:sale:offers:read`
* Zamówienia `allegro:api:orders:read`
* Opłaty `allegro:api:billing:read`

Aplikacja udostępnia wybrane wyniki uprawnionym klientom MCP. W odpowiedziach dotyczących zamówień pomija nazwiska, adresy i dane kontaktowe kupujących. Nie zmienia ofert ani zamówień i nie wysyła wiadomości do kupujących.

## Kontakt

Pytania techniczne można zgłaszać w zakładce Issues tego repozytorium. Zgłoszenia są publiczne. Prosimy nie podawać w nich danych osobowych, haseł ani kluczy dostępu.
