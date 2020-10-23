# Tool na development databázy

Podporované a testované DB systémy:
* Postgresql
* MSSQL (bez podpory vygenerovania štruktúry databázy)

Podporované a testované OS:
* Linux
* MacOS

## Postup inštalácie
1. Vytvorenie python virtualenv
    ```bash
    $ virtualenv .venv
    $ source .venv/bin/activate
    ```

2. Nainštalovanie python requirements
    ```bash
    $ pip install -r requirements.txt
    ```

3. Inštalácia *pg_dump* (závisí od OS)
4. Inštalácia package
    ```bash
    $ python setup.py install
    ```

## Popis 
Databázový tool pracuje s SQL skriptami v rámci 3 lokálnych foldrov:
* migrations/ - jednorázové migračné skripty databázy (create table, alter table, ....), tieto skripty sú spustené 1x.
* repeatable/ - migračné skripty spúšťané opakovane vždy pri spúšťaní migrácie 
    * používa sa napr. na udržiavanie funkcií a views.
* structure/ - adresár s exportom štruktúry databázy. Obsahuje create sql pre všetky table a views v databáze.

Databáza updržuje stav databázy v tabuľke public.db_version, kde zaznamenáva, ktorý migračný skript bol spustený.

## Použitie
### Vytvorenie nového migračného skriptu:
```bash
$ create_migration.py
```
Tool vyžiada dva vstupy
* prefix: je možné zadať prefix pre vytvorený file, v prípade ak je súčasťou prefixu "/" na konci (napr. 2.0/) vytvorí file do daného foldra
* suffic: human readable popis file (napr. table_foo_create)
* výsledná migrácia: 2.0/YYMMDD.XXX_suffix.sql (kde XXX je poradové číslo migrácie v rámci daného dňa)


### Spustenie migrácie
* Potrebné definovať ENV premennú s názvom CONNECTION_URL
    * je možné ju definovať v rámci systému (napr. docker)
    * lokálne do file .env
    * hodnota je valídny string podľa https://docs.sqlalchemy.org/en/13/core/engines.html#database-urls

* Spustenie migrácie:
    * ```bash
        $ patch_database.py
      ```
    * podporuje option -y --> nie je nutné potvrdiť pripojenie ku DB

### Vygenerovanie štruktúry db
```bash
$ get_db_structure.py
```

## Vytvorenie image pre komponent databasea
```bash
$ docker-compose build 
```

## Vytvorenie migračného docker image
```dockerfile
FROM databasea:latest AS database-migration

ADD ./migrations /data/migrations
ADD ./repeatable /data/repeatable
```