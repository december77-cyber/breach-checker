ZAD.1

https://github.com/december77-cyber/breach-checker/actions/runs/49986112835

   /site/index.html
      L14 |        <h1>Breach Checker
                   ^ Tag must be paired, missing: [ </h1> ], start tag match failed [ <h1> ] on line 14. (tag-pair)

https://github.com/december77-cyber/breach-checker/actions/runs/49986437413

We wcześniejszej wersji pipeline'u w docker-compose.ci.yml z rejestru pobierany był wyłącznie obraz backend, natomiast frontend był budowany na nowo z repozytorium dopiero w jobie verify. Teraz oba obrazy (backend i frontend) są pobierane z GHCR po tagu commita, dzięki czemu test dymny weryfikuje dokładnie te same zbudowane obrazy produkcyjne, które faktycznie trafią na produkcję.

ZAD.2