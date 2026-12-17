# LombMixMCP

W LombMix korzystamy z oficjalnego API Allegro, żeby sprawdzać dane sprzedażowe i przygotowywać oferty w Allegro Sandbox. Aplikacja służy wyłącznie do wewnętrznych testów firmy.

## Co sprawdzamy

W środowisku Allegro Sandbox możemy sprawdzić cenę i dostępność oferty, status zamówienia oraz opłaty naliczone przez Allegro. W trybie demonstracyjnym aplikacja korzysta z przykładowych danych i nie łączy się z Allegro.

## Jak przygotowujemy ofertę

Agent MCP wyszukuje produkt w katalogu Allegro po nazwie lub numerze GTIN. Sprawdza wariant i wymagania kategorii, a następnie przygotowuje lokalny szkic z identyfikatorem wybranego produktu, ceną i liczbą sztuk.

Właściciel konta sprawdza szkic w panelu. Dopiero po jego zatwierdzeniu aplikacja wysyła ofertę do Sandbox ze statusem `INACTIVE`. W panelu można sprawdzić wynik zapisu i błędy wskazane przez Allegro. Aktywacja oferty testowej wymaga osobnego potwierdzenia przez właściciela.

## Uprawnienia i dane

Właściciel konta testowego udziela dostępu w Allegro. Do przygotowania lokalnego szkicu i sprawdzania danych aplikacja korzysta z czterech uprawnień do odczytu.

* Dane konta `allegro:api:profile:read`
* Oferty `allegro:api:sale:offers:read`
* Zamówienia `allegro:api:orders:read`
* Opłaty `allegro:api:billing:read`

Jeśli właściciel włączy w panelu zapis ofert, aplikacja poprosi dodatkowo o uprawnienie do zarządzania ofertami `allegro:api:sale:offers:write`. Obejmuje ono także publikację. Agent MCP nie może samodzielnie zapisać ani aktywować oferty w Allegro.

Aplikacja udostępnia wybrane wyniki uprawnionym klientom MCP. W odpowiedziach dotyczących zamówień pomija nazwiska, adresy i dane kontaktowe kupujących. Nie zmienia zamówień i nie wysyła wiadomości do kupujących.

## Kontakt

Pytania techniczne można zgłaszać w zakładce Issues tego repozytorium. Zgłoszenia są publiczne. Prosimy nie podawać w nich danych osobowych, haseł ani kluczy dostępu.
