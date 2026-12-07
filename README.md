# Strona testowa: piaskownica zasiewana ze źródła (PoC)

To repozytorium buduje stronę testową z kodu jednej gałęzi repozytorium
źródłowego (`Kinoll/flary-poc-prod`) i z własnych treści testowych.
Kod strony tu nie mieszka i nikt go tu nie przenosi.

W repozytorium są tylko:

- `content-test/`, `assets-test/` - kopia wzorcowych treści testowych źródła;
  to tu zapisuje CMS strony testowej (piaskownica);
- `source-ref` - jedna linia: nazwa gałęzi źródła, którą testujemy;
- `.seeded-from` - co i skąd skopiowano ostatnio (pisze go skrypt);
- `.github/workflows/build.yml` i `tools/seed.py` - zasiewanie i budowanie.

Przy każdym pushu na `master` (także publikacji w CMS-ie) i przy ręcznym
uruchomieniu workflow najpierw zasiewa piaskownicę, jeśli trzeba, potem
pobiera kod źródła z tej samej gałęzi, podstawia treści testowe z tego
repozytorium i buduje stronę akcją budowania źródła
(`.github/actions/site-build`, ta sama co dla produkcji).

## Jak przetestować gałąź

Zmień jedną linię w `source-ref` na nazwę gałęzi źródła i zrób commit na
`master` (przez stronę GitHuba albo git). Historia tego pliku to dziennik,
co kiedy było testowane. Powrót: wpisz z powrotem `master`.

Zmiana nazwy gałęzi zawsze kopiuje treści testowe z nowej gałęzi, więc
treści pasują do testowanego kodu. Gałąź sprzed wspólnej akcji budowania
(bez `.github/actions/site-build`) kończy się jednym błędem „No shared build
action” - trzeba ją przenieść (rebase) na aktualny `master` źródła. Szkic
CMS-a (`cms/*`) dostaje osobny komunikat: szkice sprawdza się w podglądzie
nadchodzącego wydania, a gałęzi CMS-a się nie przenosi.

## Kiedy treści testowe się odświeżają

- inna gałąź w `source-ref`: zawsze;
- ta sama gałąź, wzorce w źródle się zmieniły, piaskownica nietknięta od
  ostatniego zasiewu: same;
- ta sama gałąź, wzorce się zmieniły, ale w piaskownicy ktoś coś zmienił:
  nie; w podsumowaniu przebiegu jest uwaga „Sandbox not refreshed”;
- ręcznie: Actions → „Seed and build the test site” → Run workflow →
  zaznacz „refresh”. To odrzuca zmiany w piaskownicy.

Szkic z CMS otwarty przed odświeżeniem po publikacji przywraca swoją wersję
całego pliku, także to, co odświeżenie w nim zmieniło. Jeśli szkic i
odświeżenie zmieniły te same linie, CMS nie ostrzega: zapisuje plik ze szkicu
(commit „Force merge of: …”).

## Jak odzyskać odrzucone zmiany

Odświeżenie to zwykły commit „Seed from <gałąź>@<sha>”; poprzednie treści
zostają w historii. Żeby je przywrócić:

```sh
git revert <sha commitu „Seed from …”>
git push
```

Wpis, który ma zostać na stałe (wszędzie, także w podglądach gałęzi i
lokalnie), trzeba przenieść pull requestem do `content-test/` źródła.

## Bezpieczeństwo

- Zasiewanie (jedyne zadanie z prawem zapisu) uruchamia tylko
  `tools/seed.py` z tego repozytorium. Źródło jest pobierane do
  tymczasowego repozytorium i czytane gitem; z gałęzi nic się nie wykonuje.
- Kopiowane są wyłącznie pliki z `content-test/` i `assets-test/`: bez
  dowiązań symbolicznych, submodułów i plików `.git*` (poza `.gitkeep`),
  najwyżej 5000 plików i 100 MB. Do budowania idą tylko zwykłe pliki.
- `source-ref` musi być nazwą gałęzi tego jednego źródła - nie sha, nie tag,
  nie inne repozytorium.
- Budowanie (kod gałęzi) działa bez prawa zapisu do repozytorium, z
  uprawnieniami tylko do publikacji na Pages.
- Znane ograniczenie PoC: `tools/seed.py` i `.github/` leżą na `master`, do
  którego pisze token CMS-a; zmieniony skrypt mógłby wskazać budowaniu dowolny
  commit źródła. Opis i dwa sposoby zamknięcia: `POC.md`, „Known limitations”.

Testy: `python3 -m unittest discover -s tests`.
