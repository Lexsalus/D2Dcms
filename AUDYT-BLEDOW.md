# Audyt błędów — D2Dcms

Data przeglądu: 2026-12-02  
Zakres: gałąź `main`, przegląd statyczny kodu. Nie uruchamiałem testów ani nie zmieniałem plików źródłowych. W bazie Supabase nie wykonywałem zmian. Próba odczytowego połączenia z użyciem klucza z podanego pliku zakończyła się HTTP 401, więc bieżące uprawnienia i stan bazy nie zostały zweryfikowane.

## Znalezione problemy

### P1 — Dane do automatycznej weryfikacji wizyty pochodzą od klienta

W `supabase/01_schema.sql:296-305, 378-383, 405-408` backend oblicza ocenę wizyty na podstawie wpisów w tabeli `photos`, ale zalogowany handlowiec może sam zapisać `ocr_text`, `phash` i `file_age_ms`. Może też ustawić własne współrzędne GPS przez dozwolone pola `gps_lat`, `gps_lng`, `gps_accuracy`. Funkcja `fc_verify` ufa tym wartościom, więc spreparowane metadane mogą doprowadzić do automatycznego zatwierdzenia wizyty bez potwierdzenia, że zdjęcia lub lokalizacja są prawdziwe.

**Do poprawy:** obliczać OCR, hash i metadane obrazu po stronie serwera na podstawie przesłanego pliku; dane GPS traktować jako sygnał niewiarygodny albo potwierdzać je mechanizmem odpornym na modyfikację klienta. Do tego czasu nie traktować `AUTO_VERIFIED` jako wiarygodnego dowodu wykonania wizyty.

### P1 — RPC wysłania wizyty może ominąć kontrolę właściciela przy wywołaniu anonimowym

W `supabase/01_schema.sql:291-297, 411-414` funkcja `submit_visit` jest `SECURITY DEFINER`, a jej kontrola porównuje `v.user_id <> auth.uid()`. Dla wywołania anonimowego `auth.uid()` jest NULL, więc porównanie daje NULL, a warunek `IF` nie odrzuca wywołania. Migracja przyznaje `EXECUTE` roli `authenticated`, ale nie odbiera domyślnego `EXECUTE` roli `PUBLIC`. Jeśli standardowe uprawnienia PostgreSQL są zachowane, RPC może być dostępne bez logowania; osoba znająca identyfikator otwartej wizyty może ją wysłać i zmienić jej status.

**Do poprawy:** jawnie odebrać `EXECUTE` rolom `PUBLIC` i `anon`, przyznać je wyłącznie `authenticated`, oraz odrzucać żądanie, gdy `auth.uid() IS NULL` lub `v.user_id IS DISTINCT FROM auth.uid()`. Sprawdzić rzeczywiste uprawnienia funkcji w Supabase.

### P1 — Funkcja zwracająca dane wizyty nie ma kontroli dostępu

`supabase/02_extras.sql:28-41` (ponownie definiowana w `supabase/04_case_type.sql:7+`) tworzy funkcję `fc_visit_json` jako `SECURITY DEFINER`. Zwraca ona adres, notatkę, wynik, współrzędne GPS i dane wizyty, ale nie sprawdza roli ani zakresu użytkownika. W tych migracjach nie ma też odebrania uprawnień `EXECUTE`; domyślne uprawnienie `PUBLIC` może udostępnić ją jako RPC.

**Do poprawy:** odebrać `EXECUTE` rolom `PUBLIC`, `anon` i `authenticated` (funkcja jest używana wewnętrznie przez trigger webhooka), a następnie potwierdzić jej ACL w działającej bazie.

### P1 — Blokada PIN-u prawdopodobnie nie zapisuje błędnych prób

W `supabase/03_pin.sql:37-41` funkcja `fc_check_pin` zwiększa licznik błędnych prób, a zaraz potem zgłasza wyjątek. Wyjątek wycofuje transakcję funkcji, więc zmiana licznika i wpis audytowy zostają wycofane. W efekcie opisana blokada po pięciu próbach może nie zadziałać, co ułatwia zgadywanie PIN-u 4–6 cyfr.

**Do poprawy:** zapisywać nieudaną próbę bez wywoływania wyjątku w tej samej transakcji (np. zwracać kod błędu i obsłużyć go w Edge Function) oraz dodać ograniczanie prób na poziomie serwera, także według IP.

### P2 — Service worker buforuje odpowiedzi API, w tym dane zalogowanego użytkownika

W `app/sw.js:7-22` service worker przechwytuje wszystkie żądania GET i zapisuje każdą poprawną odpowiedź w Cache API. Przy odczycie offline dopasowuje żądania z `ignoreSearch: true`, więc różne zapytania z parametrami mogą trafić na ten sam wpis cache. Obejmuje to również odpowiedzi Supabase zawierające dane użytkownika lub podpisane adresy zdjęć; cache nie jest czyszczony przy wylogowaniu ani zmianie konta.

**Do poprawy:** buforować wyłącznie statyczne zasoby aplikacji z jej własnego originu. Nie zapisywać odpowiedzi API, danych uwierzytelnionych ani podpisanych URL-i.

### P2 — Handlowiec nie może odczytać własnych zdjęć po wznowieniu wizyty

W `supabase/01_schema.sql:426-428` polityka Storage `photos_read` dopuszcza odczyt tylko dla admina i managera. Aplikacja handlowca przy wznowieniu wizyty odtwarza zdjęcia przez `S.photoUrl` (`app/js/screens/visit.js:32-33`; URL jest pobierany w `assets/js/data/store-sb.js:438-445`). Tworzenie podpisanego URL-a wymaga odczytu obiektu, więc handlowiec po ponownym otwarciu nie dostanie zdjęcia z Storage, mimo że wiersz zdjęcia jest widoczny.

**Do poprawy:** dodać ograniczoną politykę odczytu dla handlowca do zdjęć z jego własnej, niezakończonej wizyty; po wysłaniu wizyty nadal blokować dostęp zgodnie z polityką retencji.

### P2 — RPC decyzji pozwala rozstrzygnąć wizytę przed jej wysłaniem

W `supabase/01_schema.sql:316-326` `decide_visit` sprawdza rolę i zakres zespołu, ale nie weryfikuje `submitted_at` ani statusu wizyty. Admin lub manager może więc wywołać RPC dla wizyty `IN_PROGRESS` i ustawić jej decyzję/status, omijając kolejkę i kontrolę zdjęć.

**Do poprawy:** dopuścić decyzję tylko dla wysłanej wizyty w dozwolonym statusie, np. `TO_REVIEW`; osobno i jawnie obsłużyć ponowne otwarcie rozstrzygniętej wizyty.

### P2 — Import raportuje nieudane wiersze jako dodane

W `assets/js/data/store-sb.js:314-320` błąd wstawienia partii zwiększa `err`, ale `added` nadal zwraca `ok.length`, czyli liczbę przygotowanych wierszy. Interfejs może poinformować, że adresy dodano, mimo że baza odrzuciła całą partię.

**Do poprawy:** liczyć sukcesy na podstawie odpowiedzi bazy (lub zwracać osobno liczbę przygotowanych, dodanych i odrzuconych rekordów).

### P2 — Sprzątanie testu E2E może usuwać niepowiązane pliki

W `tests/e2e-supabase.mjs:151` sprzątanie usuwa każdy plik z katalogu głównego zaczynający się od `e2e-`, nie tylko pliki utworzone w bieżącym uruchomieniu. Może skasować wcześniejsze pliki użytkownika o takim prefiksie.

**Do poprawy:** zapisywać dokładne ścieżki plików utworzonych przez test i usuwać wyłącznie te pliki; nie usuwać wszystkich elementów na podstawie prefiksu.

## Ograniczenia przeglądu

Przegląd był statyczny i obejmował kod źródłowy dostępny w repozytorium. Nie uruchamiałem testów, nie łączyłem się skutecznie z Supabase i nie potwierdziłem, czy aktualne ACL bazy odpowiadają migracjom.