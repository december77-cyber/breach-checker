# Zadanie 7

## 1. Raport podatności – `SECURITY.md`

Wyniki skanów obrazów `:prod` po `docker build --pull`:

```text
breach-checker-frontend:prod (alpine 3.24.4) – bez --ignore-unfixed:
Total: 3 (HIGH: 3, CRITICAL: 0)

breach-checker-frontend:prod (alpine 3.24.4) – z --ignore-unfixed:
Total: 3 (HIGH: 3, CRITICAL: 0)

breach-checker-backend:prod (debian 13.8) – bez --ignore-unfixed:
Total: 56 (HIGH: 56, CRITICAL: 0)

breach-checker-backend:prod (debian 13.8) – z --ignore-unfixed:
Total: 9 (HIGH: 9, CRITICAL: 0)
```

Flaga `--pull` wyraźnie zmniejszyła liczbę podatności w obrazie `breach-checker-frontend:prod` (spadek z 13 do 3), ponieważ w rejestrze pojawiła się nowsza wersja obrazu bazowego `nginx:alpine` z poprawkami pakietów systemowych Alpine. Dla `breach-checker-backend:prod` obraz bazowy `python:3.12-slim` nie miał nowszej wersji niż w lokalnym cache, natomiast w bazie podatności Trivy pojawiły się nowe CVE od poprzedniego skanu, przez co łączna liczba podatności wzrosła (z 54 do 56 oraz z 1 do 9 z dostępną poprawką).

## 2. Utwardzenie kontenera w działaniu

Ostatnia linia błędu z logów backendu przed dodaniem `tmpfs`:

```text
FileNotFoundError: [Errno 2] No usable temporary directory found in ['/tmp', '/var/tmp', '/usr/tmp', '/app']
```

Wynik poleceń weryfikujących w konfiguracji produkcyjnej (po dodaniu `tmpfs: - /tmp`):

```text
$ docker compose exec backend touch /etc/test
touch: cannot touch '/etc/test': Read-only file system

$ docker compose exec backend touch /tmp/test
(kod wyjścia 0 – plik utworzony w pamięci tmpfs)

$ docker compose exec backend grep CapEff /proc/1/status
CapEff:	0000000000000000
```

Wynik `docker compose exec backend pytest` w konfiguracji deweloperskiej (potwierdzający, że bind mount kodu pozostaje zapisywalny mimo `read_only: true`):

```text
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collecting ... 
collected 8 items                                                              

tests/test_check.py ....F...                                             [100%]

=================================== FAILURES ===================================
_____________________ test_uppercase_leaked_hash_is_found ______________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_leaked_hash_is_found(client):
        # W bazie skróty są zapisane małymi literami - usunięcie .lower() spowoduje błąd tego testu
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:29: AssertionError
=========================== short test summary info ============================
FAILED tests/test_check.py::test_uppercase_leaked_hash_is_found - assert 400 == 200
========================= 1 failed, 7 passed in 0.03s ==========================
```

*(Uwaga: test `test_uppercase_leaked_hash_is_found` nie przeszedł z powodu braku `.lower()` w `backend/app.py` z poprzedniego zadania, natomiast samo uruchomienie `pytest` i zapis cache w katalogu projektu działa poprawnie.)*

Opcja `read_only: true` montuje cały system plików kontenera wyłącznie do odczytu (uniemożliwiając zapis poza jawnymi wolumenami i `tmpfs`), `cap_drop: [ALL]` odbiera procesom wszystkie uprawnienia jądra Linux (capabilities), a `security_opt: [no-new-privileges:true]` blokuje możliwość eskalacji uprawnień w trakcie działania (np. przez bity `setuid`/`setgid`). Podczas gdy `USER appuser` ogranicza zapis wyłącznie przez uprawnienia uniksowe konkretnego użytkownika (które można by próbować obejść lub które nie blokują katalogów z prawem zapisu dla innych użytkowników), `read_only: true` wymusza blokadę zapisu na poziomie samego montowania systemu plików dla wszystkich procesów w kontenerze, niezależnie od ich UID.

## 3. Sekret w usuniętym pliku

Wynik `docker history sekret-demo:plik`:

```text
IMAGE          CREATED        CREATED BY                                      SIZE      COMMENT
134b25effe83   1 second ago   RUN /bin/sh -c rm /tmp/klucz.txt # buildkit     8.19kB    buildkit.dockerfile.v0
<missing>      1 second ago   RUN /bin/sh -c test -s /tmp/klucz.txt && ech…   4.1kB     buildkit.dockerfile.v0
<missing>      1 second ago   COPY klucz.txt /tmp/klucz.txt # buildkit        12.3kB    buildkit.dockerfile.v0
<missing>      4 weeks ago    CMD ["/bin/sh"]                                 0B        buildkit.dockerfile.v0
<missing>      4 weeks ago    ADD alpine-minirootfs-3.22.8-aarch64.tar.gz …   9.2MB     buildkit.dockerfile.v0
```

Odzyskana zawartość pliku z warstw obrazu:

```text
tajny-klucz-kuba
```

Instrukcja `RUN rm /tmp/klucz.txt` nie usunęła sekretu z obrazu, ponieważ każda instrukcja w `Dockerfile` tworzy nową, niezmienną warstwę – `rm` jedynie oznacza plik jako usunięty w warstwie końcowej (tzw. whiteout), podczas gdy jego oryginalna treść pozostaje nienaruszona we wcześniejszej warstwie `COPY`. Klucz potrzebny wyłącznie podczas budowania należało przekazać za pomocą flagi `docker build --secret` oraz zamontować go tymczasowo tylko na czas jednej instrukcji przez `RUN --mount=type=secret,...`.
