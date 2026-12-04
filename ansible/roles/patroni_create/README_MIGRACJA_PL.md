# Migracja zwykłego PostgreSQL do Percona PostgreSQL + Patroni

Poniżej opisuję przejście ze zwykłego PostgreSQL na klaster tworzony przez
rolę `patroni_create`. Zakładam, że wykorzystujesz obecną VM jako jeden
z trzech węzłów i możesz zatrzymać aplikację na czas migracji.

Dane przeniesiesz przez dump i odtworzenie na nowym klastrze. Stary katalog
danych zostawisz, a przed zmianą pakietów zrobisz dodatkowo kopię całej VM.
Dzięki temu będzie do czego wrócić, jeśli migracja się nie uda.

Rola instaluje PostgreSQL **18** na Rocky Linux **9**. Jeśli źródło ma wersję
nowszą niż 18, ta instrukcja nie jest właściwą drogą migracji. Najpierw
przećwicz te kroki na kopii VM, żeby sprawdzić czas importu i zgodność aplikacji.
Jeśli któreś polecenie zwróci błąd, wyjaśnij go przed przejściem dalej.

## 1. Sprawdź, gdzie masz starego PostgreSQL

Na obecnej VM sprawdź nazwę usługi:

```bash
systemctl list-unit-files 'postgresql*'
```

W przykładach przyjmuję usługę `postgresql-15.service`, binaria
`/usr/pgsql-15/bin`, socket `/var/run/postgresql`, port `5432` i bazę `app`.
**Podstaw swoje wartości**, szczególnie wersję w ścieżce i nazwie usługi.
W tej samej sesji terminala ustaw:

```bash
OLD_SERVICE=postgresql-15.service
OLD_BIN=/usr/pgsql-15/bin
OLD_SOCKET=/var/run/postgresql
OLD_PORT=5432
```

Następnie sprawdź wersję, katalog danych, konfigurację i listę baz:

```bash
sudo -u postgres "$OLD_BIN/psql" -X -h "$OLD_SOCKET" -p "$OLD_PORT" \
  -d postgres -c 'SELECT version();' \
  -c 'SHOW data_directory;' \
  -c 'SHOW config_file;' \
  -c 'SHOW hba_file;' \
  -c 'SHOW shared_preload_libraries;' \
  -c '\l+' \
  -c '\du+' \
  -c "SELECT spcname, pg_tablespace_location(oid) FROM pg_tablespace;"

sudo systemctl cat "$OLD_SERVICE"
sudo systemctl is-enabled "$OLD_SERVICE"
```

Zapisz te wyniki poza VM. Będziesz potrzebować starej nazwy usługi, ścieżek
oraz informacji, czy miała włączony autostart.

W każdej bazie sprawdź rozszerzenia, np.:

```bash
sudo -u postgres "$OLD_BIN/psql" -X -h "$OLD_SOCKET" -p "$OLD_PORT" \
  -d app -c 'SELECT extname, extversion FROM pg_extension;'
```

Sprawdź przed migracją, czy masz ich wersje dla PostgreSQL 18. Rola nie
instaluje automatycznie wszystkich rozszerzeń. Jeśli masz osobne tablespace'y
lub WAL na innym dysku, zapisz też te lokalizacje — kopia VM musi je objąć.

## 2. Przygotuj rolę i pozostałe dwie VM

Przygotuj trzy VM z Rocky Linux 9, adresy IP i certyfikaty wymagane przez
rolę. Zapewnij miejsce na nową bazę, indeksy i WAL, zostawiając stare dane
nietknięte. Nowy katalog danych tej roli to:

```text
/var/lib/percona-pgsql/18/data
```

Sprawdź, że nie jest to Twój stary katalog danych ani symlink do niego.
Tak samo `/var/lib/etcd` nie może zawierać danych innego działającego klastra.

Ponieważ chcesz zachować hostname i korzystać z DNS środowiska, w używanej
kopii `tasks/prepare_hosts.yml` usuń albo zakomentuj całe taski:

- `Set hostname`;
- `Set hosts file`.

**W kodzie roli te taski nadal są — ten README ich nie wyłącza.** Aliasy
`pg1`, `pg2`, `pg3` możesz zostawić. W `ansible_host` wpisz adresy IPv4 VM,
bo rola wykorzystuje je również w regułach firewalla.

W zmiennych grupy `pg` ustaw przynajmniej poniższe wartości. Nazwę bazy,
użytkownika, adresy i ustawienia NetApp dopasuj do swojego środowiska:

```yaml
patroni_create_inventory_group: pg
patroni_create_cluster_name: produkcja_pg18
patroni_create_wipe_existing_cluster: false
patroni_create_recovery_mode: false

patroni_create_app_db_name: app
patroni_create_app_user: app_login
patroni_create_management_cidr: 192.0.2.50/32
patroni_create_app_cidrs:
  - 192.0.2.100/32

patroni_create_s3_backup_prefix: /pgbackrest/produkcja_pg18
patroni_create_s3_dump_prefix: pgdump/produkcja_pg18
patroni_create_enable_alloy: false
```

Adresy `192.0.2.x` są przykładowe. Wpisz poprawny adres administracji, żeby
firewall nie odciął SSH. Dla innych baz i użytkowników dodaj odpowiednie
`patroni_create_pg_hba_additional`. Nie kopiuj starego HBA w całości.

Uzupełnij pozostałą konfigurację z [README roli](README.md), w tym NetApp,
certyfikaty i sekrety w Vault. Preflight wymaga haseł `postgres`, `replicator`,
aplikacji i użytkownika migracyjnego oraz poświadczeń S3. Certyfikaty muszą
obejmować używane adresy i nazwy; lokalne sprawdzanie REST wymaga `127.0.0.1`.
Użyj osobnych prefixów backupów, żeby nowa retencja nie usuwała starych kopii.

## 3. Zatrzymaj aplikację i zrób końcowe dumpy

Od tego kroku zaczyna się przerwa w działaniu aplikacji.

Zatrzymaj aplikację, workery, zadania cron, importy i wszystko inne, co zapisuje
do bazy. Zamknij również stare połączenia z poolera. Nie pozwól, żeby któryś
klient połączył się ponownie w trakcie eksportu. Jeśli baza ma własne zadania
lub subskrypcje zmieniające dane, zatrzymaj je również.

Zapisz liczbę rekordów i ostatnie identyfikatory w kilku ważnych tabelach.
Później porównasz je z nową bazą.

Na starej VM przygotuj katalog na dumpy:

```bash
sudo install -d -o postgres -g postgres -m 0700 /var/tmp/pg-migracja
```

Wyeksportuj role i pozostałe obiekty globalne:

```bash
sudo -u postgres "$OLD_BIN/pg_dumpall" \
  -h "$OLD_SOCKET" -p "$OLD_PORT" \
  --globals-only --quote-all-identifiers \
  --file=/var/tmp/pg-migracja/globals.sql
```

Wyeksportuj bazę `app`:

```bash
sudo -u postgres "$OLD_BIN/pg_dump" \
  -h "$OLD_SOCKET" -p "$OLD_PORT" \
  --format=custom --quote-all-identifiers \
  --dbname=app --file=/var/tmp/pg-migracja/app.dump
```

Powtórz `pg_dump` dla każdej bazy, którą chcesz przenieść, zapisując osobny plik.
Jeśli trzymasz własne dane w bazie `postgres`, ją też wyeksportuj.
Własne zmiany w bazach szablonowych wymagają osobnego przeniesienia.

Sprawdź, czy polecenia zakończyły się bez błędów, i zapisz sumy plików:

```bash
sudo bash -c 'cd /var/tmp/pg-migracja && sha256sum globals.sql *.dump > SHA256SUMS'
```

Skopiuj **cały katalog `/var/tmp/pg-migracja` na inny serwer lub niezależny
zasób backupowy**, którego nie cofnie przywrócenie VM. Sprawdź tam pliki przez
`sha256sum --check SHA256SUMS`. Dumpy zawierają dane i hashe haseł, więc dostęp
do nich powinny mieć tylko uprawnione osoby.

## 4. Zatrzymaj starego PostgreSQL i zrób kopię VM

Na starej VM, po udanym eksporcie:

```bash
sudo systemctl stop "$OLD_SERVICE"
sudo systemctl disable "$OLD_SERVICE"
sudo systemctl mask "$OLD_SERVICE"
```

Sprawdź, czy stara instancja faktycznie się zatrzymała:

```bash
sudo systemctl is-active "$OLD_SERVICE"
ps -ef | grep '[p]ostgres'
sudo ss -ltnp 'sport = :5432'
```

Usługa ma być nieaktywna, a stary proces PostgreSQL nie może dalej działać.
Wyłącz też jego stare timery backupów i inne mechanizmy automatycznego startu.

Teraz wyłącz VM i zrób jej pełny backup lub odtwarzalny komplet snapshotów
**wszystkich dysków**, w tym systemowego, PGDATA, WAL i tablespace'ów.
Jeśli dane są na zewnętrznym LUN/NFS, zabezpiecz je oddzielnie przy nadal
zatrzymanej bazie. Sam snapshot dysku systemowego nie wystarczy.

Zapisz identyfikatory kopii poza VM i sprawdź możliwość ich odtworzenia
w izolowanej sieci. Dopiero potem uruchom VM ponownie. Stary PostgreSQL ma
pozostać zatrzymany i zablokowany.

**Nie kasuj starego katalogu danych.** Kopia całej VM jest potrzebna także
po to, żeby odzyskać stare pakiety i konfigurację po instalacji Percony.

## 5. Przygotuj pakiety i uruchom nowy klaster

Nie uruchamiaj starej usługi ani ręcznego `initdb`. Nowy PostgreSQL ma
wystartować pod kontrolą Patroni, z pustym nowym katalogiem danych.

Jeśli pakiety Community kolidują z Perconą, usuń tylko konkretne konfliktujące
pakiety, po zabezpieczeniu VM. Listę ustal podczas próby na kopii; zależy od
wersji i repozytorium starej instalacji. Najpierw obejrzyj transakcję DNF
z `--assumeno`. Nie usuwaj zbiorczo `postgresql*` i nie kasuj danych.

Na kontrolerze Ansible utwórz plik `playbooks/migrate_cluster.yml`:

```yaml
---
- name: Utworz pusty klaster do migracji
  hosts: pg
  become: true
  any_errors_fatal: true
  roles:
    - role: patroni_create
```

Używamy tego prostego playbooka, ponieważ `create_cluster.yml` dodatkowo
wykonuje przykładowy SQL tworzący bazę i użytkowników. Przy imporcie istniejącej
bazy te dodatkowe zmiany nie są potrzebne.

Z głównego katalogu repozytorium, z przygotowanym `ansible.cfg`, uruchom:

```bash
ansible-playbook -i inventory/servers.yml playbooks/migrate_cluster.yml \
  --ask-vault-pass \
  -e '{"patroni_create_wipe_existing_cluster": false, "patroni_create_recovery_mode": false}'
```

Uruchom dla wszystkich trzech węzłów, bez `--limit`. `recovery_mode` dotyczy
odtwarzania backupów pgBackRest, a nie importu dumpa ze starego PostgreSQL.
Nie włączaj `wipe`, żeby obejść błąd wdrożenia.

Po zakończeniu sprawdź:

```bash
sudo -u postgres patronictl -c /etc/patroni/patroni.yml list
```

Ma być jeden lider i dwie repliki w streaming, w tym dostępna replika
synchroniczna/quorum standby. Zapisz, który węzeł jest liderem — nie musi to
być `pg1`.

Rola automatycznie włącza backupy. Na czas importu zatrzymaj je **na wszystkich
trzech węzłach**:

```bash
sudo systemctl disable --now \
  patroni-full-backup.timer patroni-incre-backup.timer patroni-pgdump.timer
sudo systemctl stop \
  patroni-backup@full.service patroni-backup@incr.service patroni-pgdump.service
```

## 6. Przenieś role i odtwórz bazy na liderze

Skopiuj dumpy na aktualnego lidera do `/var/tmp/pg-migracja`, a następnie
ustaw dostęp i sprawdź sumy:

```bash
sudo chown -R postgres:postgres /var/tmp/pg-migracja
sudo chmod 0700 /var/tmp/pg-migracja
sudo find /var/tmp/pg-migracja -type f -exec chmod 0600 {} \;
sudo -u postgres bash -c 'cd /var/tmp/pg-migracja && sha256sum --check SHA256SUMS'
```

Oryginalne dumpy nadal zostaw na zewnętrznym backupie.

Zanim zaimportujesz role, zrób kopię `globals.sql` jako `roles-do-importu.sql`
i otwórz ją w edytorze. Zostaw potrzebne role aplikacji, ich ustawienia,
członkostwa i globalne granty. Usuń polecenia tworzące lub zmieniające
`postgres` i `replicator`, bo nimi zarządza Patroni. Sprawdź również ewentualną
kolizję roli `dumper` — niżej tworzymy ją osobno dla backupów.

W tej instrukcji przenosimy dane ze starych tablespace'ów do domyślnego miejsca
nowego klastra. Dlatego z pliku do importu usuń też definicje i granty starych
tablespace'ów oraz ustawienia wskazujące ich nazwy. Jeśli musisz zachować
osobny rozkład tablespace'ów, przygotuj nowe lokalizacje na wszystkich węzłach
zamiast stosować ten wariant. Nie wskazuj zachowanych starych dysków danych.
Oryginalnego `globals.sql` nie zmieniaj.

Na liderze sprawdź, że łączysz się z nową bazą:

```bash
sudo -u postgres /usr/pgsql-18/bin/psql -X -h /var/run/postgresql \
  -d postgres -c 'SELECT version(), pg_is_in_recovery();' \
  -c 'SHOW data_directory;'
```

Oczekujesz PostgreSQL 18, `pg_is_in_recovery = false` i katalogu
`/var/lib/percona-pgsql/18/data`.

Zaimportuj przygotowane role:

```bash
sudo -u postgres /usr/pgsql-18/bin/psql -X -h /var/run/postgresql \
  -d postgres -v ON_ERROR_STOP=1 \
  --file=/var/tmp/pg-migracja/roles-do-importu.sql
```

Zainstaluj na każdym węźle wymagane biblioteki rozszerzeń. Jeśli potrzebują
`shared_preload_libraries`, ustaw je w konfiguracji Patroni i zastosuj wymagany
restart przed importem. Nie zastępuj nowego `postgresql.conf` starym plikiem.

Odtwórz bazę:

```bash
sudo -u postgres /usr/pgsql-18/bin/pg_restore \
  --host=/var/run/postgresql --port=5432 --username=postgres \
  --dbname=postgres --create --no-tablespaces --exit-on-error \
  /var/tmp/pg-migracja/app.dump
```

To utworzy bazę o nazwie zapisanej w dumpie, np. `app`. Powtórz dla pozostałych
baz. Jeśli importujesz własne obiekty ze źródłowej bazy `postgres`, odtwórz jej
dump do istniejącej bazy `postgres` **bez `--create`**.

Nie importuj na replikach — dane dotrą tam przez replikację. Jeśli import
przerwie się błędem albo zmieni się lider, sprawdź stan bazy przed ponowieniem;
ponowne uruchomienie dumpa na częściowo odtworzonej bazie nie naprawi jej samo.

Na koniec zbierz statystyki dla każdej odtworzonej bazy:

```bash
sudo -u postgres /usr/pgsql-18/bin/vacuumdb \
  -h /var/run/postgresql --dbname=app --analyze-in-stages
```

## 7. Sprawdź logowanie i przygotuj backupy

Porównaj ważne tabele i ich liczniki ze starym PostgreSQL. Sprawdź też
właścicieli, uprawnienia, sekwencje i działanie aplikacji. Test połączenia
wykonaj rzeczywistym użytkownikiem aplikacji z jej serwera, przez TLS.

Jeśli stary użytkownik miał hasło zapisane jako MD5, ustaw mu ponownie hasło
w formacie SCRAM wymaganym przez nowe HBA. Na liderze otwórz `psql`:

```bash
sudo -u postgres /usr/pgsql-18/bin/psql -X -h /var/run/postgresql -d postgres
```

W środku wykonaj, podstawiając nazwę użytkownika aplikacji:

```sql
SET password_encryption = 'scram-sha-256';
\password app_login
```

Wprowadź hasło interaktywnie i ustaw je również w konfiguracji aplikacji.
Nie nadpisuj haseł `postgres` ani `replicator` hasłami ze starego dumpa.

Ponieważ pominęliśmy przykładowy SQL, utwórz też rolę do dumpów, jeśli nie
istnieje. W tej samej sesji `psql`, dla przykładowej bazy `app`:

```sql
CREATE ROLE dumper LOGIN NOSUPERUSER NOCREATEDB NOCREATEROLE NOREPLICATION;
GRANT pg_read_all_data TO dumper;
GRANT CONNECT ON DATABASE app TO dumper;
```

Przy istniejącej roli sprawdź jej przeznaczenie zamiast ponawiać `CREATE ROLE`.
Jeśli używasz RLS, sprawdź osobno możliwość wykonania pełnego dumpa tym
użytkownikiem — sam `pg_read_all_data` nie omija tych polityk.

Wyjdź z `psql` przez `\q`. Na aktualnym liderze zrób pierwszy pełny backup
po imporcie i sprawdź dump:

```bash
sudo -u postgres pgbackrest --stanza=produkcja_pg18 check
sudo -u postgres pgbackrest --stanza=produkcja_pg18 --type=full backup
sudo -u postgres pgbackrest --stanza=produkcja_pg18 info
sudo -u postgres /usr/local/lib/patroni/run-dump
```

Nazwa stanza musi odpowiadać `patroni_create_cluster_name`. Sprawdź backupy
na NetApp i ich odtworzenie na oddzielnym środowisku. Dump z `pg_back`
obejmuje jedną skonfigurowaną bazę; przy większej liczbie baz zapewnij dumpy
pozostałych. Backup fizyczny obejmuje cały klaster.

Włącz timery ponownie na wszystkich trzech węzłach:

```bash
sudo systemctl enable --now \
  patroni-full-backup.timer patroni-incre-backup.timer patroni-pgdump.timer
```

## 8. Uruchom aplikację na nowym klastrze

Zmień połączenie aplikacji na nowy klaster, sprawdź CA i hasła, a następnie
zrestartuj poolery i aplikację, żeby nie zostały stare sesje. Stary PostgreSQL
ma nadal być zatrzymany.

Połączenia zapisujące muszą trafiać do aktualnego lidera. Potrzebujesz
odpowiedniego proxy/LB albo klienta obsługującego wybór writable primary.
Ta rola nie tworzy takiego endpointu; zwykły DNS stale wskazujący `pg1`
nie przełączy aplikacji po zmianie lidera.

Sprawdź odczyt i zapis przez aplikację, stan replik oraz backupy. Zapisz czas
pierwszego produkcyjnego zapisu na nowym klastrze. Od tego momentu stare dane
nie są już aktualną kopią produkcji.

Stary katalog danych i kopię VM zachowaj do czasu potwierdzenia, że aplikacja
działa poprawnie i nowe backupy dają się odtworzyć.

## Jak wrócić do starego PostgreSQL, jeśli coś pójdzie nie tak

### 1. Zatrzymaj aplikację i zabezpiecz ewentualne nowe dane

Zatrzymaj aplikację, poolery i wszystkie zadania zapisujące dane. Odłącz ruch
od nowego klastra, ale na razie pozostaw Patroni i repliki działające.

Jeśli nie było jeszcze produkcyjnych zapisów na Patroni, przejdź do kroku 2.

Jeśli były, powrót do starej VM oznacza powrót do danych sprzed migracji.
Zrób na nowym liderze końcowe dumpy wszystkich baz i backup nowego stanu,
przy zatrzymanych klientach. Kopie zapisz poza dyskami, które będziesz
przywracać. Dopiero po zabezpieczeniu danych zatrzymaj klaster w kroku 2.

Jeżeli nowe transakcje muszą zostać zachowane, **nie uruchamiaj starej bazy
jako produkcji bez ich przeniesienia i sprawdzenia**. Najpierw napraw nowy
klaster albo wykonaj wcześniej przetestowaną migrację powrotną. Dump z PG18
nie ma gwarancji zgodności ze starszym PostgreSQL, a jego katalog danych/WAL
nie służy do cofania wersji.

Jeśli właściciel danych akceptuje odrzucenie nowych zapisów, zapisz, jakie
transakcje trzeba będzie rozliczyć, i kontynuuj powrót do starej kopii.

### 2. Zatrzymaj nowy klaster na wszystkich węzłach

Na **każdym z trzech węzłów** zatrzymaj backupy i Patroni:

```bash
sudo systemctl disable --now \
  patroni-full-backup.timer patroni-incre-backup.timer patroni-pgdump.timer
sudo systemctl stop \
  patroni-backup@full.service patroni-backup@incr.service patroni-pgdump.service
sudo systemctl disable --now percona-patroni.service
sudo systemctl mask percona-patroni.service
```

Nie zatrzymuj tylko lidera, bo Patroni wybierze następnego. Sprawdź, że procesy
nowego PostgreSQL zakończyły się; sam status usługi nie daje tej pewności
po błędzie zatrzymania. Jeśli wdrożenie było częściowe, zatrzymaj te usługi,
które faktycznie powstały. Następnie wyłącz lub odizoluj nowe VM, żeby nie
mogły przejąć ruchu podczas powrotu.

### 3. Przywróć całą starą VM z kopii zrobionej przed instalacją Percony

Przy wyłączonej VM przywróć dysk systemowy oraz wszystkie dyski danych, WAL
i tablespace'ów z tego samego punktu. Przywróć też zabezpieczone zasoby
zewnętrzne. Nie cofaj wyłącznie katalogu danych przy pozostawieniu nowych
pakietów i konfiguracji.

Uruchom odtworzoną VM z zablokowanym ruchem aplikacji. Sprawdź, że ma stare
binaria, poprawne montaże i stare konfiguracje. Inna kopia tej VM nie może
jednocześnie działać w tej samej sieci z tym samym adresem IP.

### 4. Uruchom starego PostgreSQL

Na odtworzonej VM, podstawiając starą nazwę usługi:

```bash
sudo systemctl unmask postgresql-15.service
sudo systemctl start postgresql-15.service
sudo systemctl status postgresql-15.service --no-pager -l
```

Jeśli wcześniej usługa miała autostart, przywróć go:

```bash
sudo systemctl enable postgresql-15.service
```

Sprawdź wersję, ścieżkę danych, listę baz oraz ważne tabele tak jak w kroku 1
migracji. Mają to być stary PostgreSQL i jego stare dane, a nie nowa instancja
Percony. Odtworzenie całej VM przywraca też stare pakiety i firewall.

### 5. Przywróć połączenie aplikacji

Przywróć poprzedni connection string, hasła, certyfikaty i ustawienia proxy/DNS,
jeśli je zmieniałeś. Zrestartuj poolery. Sprawdź odczyt i kontrolowany zapis
na starej bazie, a potem uruchom aplikację i jej zadania.

Przywróć stare harmonogramy backupów. Nowe węzły Patroni zostaw zatrzymane
i odłączone od ruchu. Nie kasuj ich danych ani kopii potrzebnych do analizy.

Przed pierwszym produkcyjnym zapisem na Patroni taki powrót nie odrzuca nowych
transakcji biznesowych. Po rozpoczęciu zapisów wymaga dodatkowo decyzji,
co zrobić z danymi powstałymi na nowym klastrze.

Dokumentacja poleceń: [pg_dump](https://www.postgresql.org/docs/18/app-pgdump.html),
[pg_dumpall](https://www.postgresql.org/docs/18/app-pg-dumpall.html),
[pg_restore](https://www.postgresql.org/docs/18/app-pgrestore.html).
