zad.1
z lower:
docker compose exec backend pytest -v
=================================================== test session starts ====================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0 -- /usr/local/bin/python3.12
cachedir: .pytest_cache
rootdir: /app
collected 8 items                                                                                                          

tests/test_check.py::test_leaked_hash_is_found PASSED                                                                [ 12%]
tests/test_check.py::test_unknown_hash_is_not_found PASSED                                                           [ 25%]
tests/test_check.py::test_missing_hash_field PASSED                                                                  [ 37%]
tests/test_check.py::test_plaintext_password_is_rejected PASSED                                                      [ 50%]
tests/test_check.py::test_uppercase_leaked_hash_is_found PASSED                                                      [ 62%]
tests/test_check.py::test_too_short_hash_is_rejected PASSED                                                          [ 75%]
tests/test_check.py::test_non_hex_hash_is_rejected PASSED                                                            [ 87%]
tests/test_check.py::test_non_json_body_is_rejected PASSED                                                           [100%]

==================================================== 8 passed in 0.02s =====================================================

bez lower:
testowy@MacBook-Air-3 breach-checker % docker compose exec backend pytest
=================================================== test session starts ====================================================
platform linux -- Python 3.12.16, pytest-8.4.2, pluggy-1.7.0
rootdir: /app
collected 8 items                                                                                                          

tests/test_check.py ....F...                                                                                         [100%]

========================================================= FAILURES =========================================================
___________________________________________ test_uppercase_leaked_hash_is_found ____________________________________________

client = <FlaskClient <Flask 'app'>>

    def test_uppercase_leaked_hash_is_found(client):
        # W bazie skróty są zapisane małymi literami - usunięcie .lower() spowoduje błąd tego testu
        response = client.post("/check", json={"hash": LEAKED.upper()})
>       assert response.status_code == 200
E       assert 400 == 200
E        +  where 400 = <WrapperTestResponse streamed [400 BAD REQUEST]>.status_code

tests/test_check.py:29: AssertionError
================================================= short test summary info ==================================================
FAILED tests/test_check.py::test_uppercase_leaked_hash_is_found - assert 400 == 200
=============================================== 1 failed, 7 passed in 0.03s ================================================


Wszystkie testy z zajęć przekazywały w polu hash wyłącznie małe litery (zgodne ze wzorcem [0-9a-f]{40} oraz formatem zapisu w bazie danych). Brakowało przypadku testowego sprawdzającego wielkie litery (np. LEAKED.upper()), który po usunięciu .lower() jest odrzucany przez walidację regexem [0-9a-f]{40} kodem 400.


Zad.2
testowy@MacBook-Air-3 breach-checker % curl -s -o blad.html -w "HTTP %{http_code}\n" -X POST http://localhost:8080/api/check -H "Content-Type: application/json" -d '{"hash":"7c4a8d09ca3762af61e59520943dc26494f8941b"}'

HTTP 500


docker compose ps -a

NAME                        IMAGE                                                                     COMMAND   SERVICE    CREATED          STATUS                     PORTS
breach-checker-backend-1    breach-checker-backend                                                    "flask --app app run…"   backend    51 minutes ago   Exited (1) 4 seconds ago   
breach-checker-db-1         postgres:16-alpine                                                        "docker-entrypoint.s…"   db         7 days ago       Exited (0) 2 minutes ago   
breach-checker-frontend-1   sha256:f02687b329e786845bf98124faaaece8092594afa551bc3b3ffaaad92e4b6b6b   "/docker-entrypoint.…"   frontend   7 days ago       Up 51 minutes              0.0.0.0:8080->80/tcp, [::]:8080->80/tcp

testowy@MacBook-Air-3 breach-checker % docker inspect --format '{{.State.Status}} {{.State.ExitCode}}' breach-checker-backend-1

exited 1


CONTAINER ID   NAME                        CPU %     MEM USAGE / LIMIT     MEM %     NET I/O           BLOCK I/O        PIDS
33fb997543d1   breach-checker-frontend-1   0.00%     18.57MiB / 7.748GiB   0.23%     51.6kB / 50.6kB   10.5MB / 4.1kB   11


Zad.3

Przed poprawką (`curl http://localhost:8080/nginx.conf`):
```
server {
    listen 80;

    # Pliki strony (index.html, style.css, script.js)
    location / {
        root /usr/share/nginx/html;
        index index.html;
    }

    # Wszystko pod /api/ nginx przekazuje do usługi backend w sieci Compose
    location /api/ {
        proxy_pass http://backend:5000/;
    }
}
```

Po poprawce (`curl -I http://localhost:8080/nginx.conf`):
```
HTTP/1.1 404 Not Found
Server: nginx/1.31.8
Date: Thu, 03 Dec 2026 07:30:05 GMT
Content-Type: text/html
Content-Length: 153
Connection: keep-alive
```

Obraz produkcyjny frontendu nie ma tego problemu, ponieważ w pliku `frontend/Dockerfile` instrukcja `COPY index.html style.css script.js /usr/share/nginx/html/` kopiuje do katalogu serwowanego przez nginx wyłącznie jawnie wymienione pliki strony (konfiguracja `nginx.conf` trafia osobno do `/etc/nginx/conf.d/default.conf`, a `Dockerfile` nie jest kopiowany wcale). Montowanie całego katalogu projektu do katalogu publicznego serwera WWW jest ryzykowne, ponieważ udostępnia przez HTTP wszystkie obecne tam pliki nieprzeznaczone dla użytkowników — m.in. konfiguracje serwera, `Dockerfile`, pliki `.env`, sekrety czy pliki tymczasowe — co może prowadzić do wycieku wrażliwych danych i informacji o infrastrukturze.
