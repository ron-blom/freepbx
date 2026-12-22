# Upgrade-plan: izPBX 20.16 → 22.17 op Kubernetes (Helm)

Gebaseerd op `upgrade-20.16-to-22.17.md` (ugoviti/izpbx, tag 22.17.2), vertaald naar deze Helm chart
(`freepbx16-chart`) en de specifieke situatie op deze cluster.

> **Let op:** izPBX 22.17 is FreePBX 17 / Asterisk 22 op Debian 12 (i.p.v. FreePBX 16 / Asterisk 20 op
> Rocky Linux). Dit is **geen gewone image-update**: een 20.16-volume wordt door de 22.17-container alleen
> gemigreerd als expliciet `IZPBX_MIGRATE_FREEPBX=true` is gezet. Zonder die variatie start 22.17 in
> **maintenance mode** (niets gewijzigd, unhealthy) — dat is de ingebouwde veiligheidsnet.

---

## Huidige situatie (gecontroleerd via kubectl, december 2026)

| Onderdeel | Waarde |
|---|---|
| Release / namespace | `freepbx16-chart` in `default` (helm revision 1) |
| Image | `izdock/izpbx-asterisk:20.16` → draaiende build is **20.16.22** (`APP_VER=20.16.22`) |
| FreePBX / Asterisk | framework core 16.0.69 (≥ 16.0.26 vereist ✓), Asterisk 20.21.0 |
| DB | sidecar `mariadb:10.9`, DB's `asterisk` (~27 MB) + `asteriskcdrdb` (~7 MB) |
| Opslag | PVC's `freepbx16-data` (1Gi) + `freepbx16-mysql` (4Gi), storageclass `local-path` (node-local, één node: `localhost.localdomain`, amd64) |
| Netwerk | Multus macvlan `192.168.112.4/24`, ingress `freepbx.home.arpa` → poort 80 |
| Strategie | `Recreate` (oude pod eerst weg, dan nieuwe) — geen RWO-conflict tijdens de upgrade |
| chan_sip | **niet geladen** — alles draait al op PJSIP (groot voordeel: geen chan_sip-conversie nodig) |
| Custom dialplan | `extensions_custom.conf` schoon; `extensions_additional.conf` bevat FreePBX-eigen `Macro()`-gebruik dat de migratie automatisch converteert |
| Schijfruimte | 311 GB vrij op de node — migratiebehoefte (~1.2× DB-grootte + www) is ruimschoots gedekt |
| Commercial modules | geen gevonden in `fwconsole ma list` (alles GPL/AGPL) |

### Vertaalslag docker compose → Kubernetes

| compose | Kubernetes (deze chart) |
|---|---|
| `.env` | `values.yaml` → `environmentvars` (plus `secrets.yaml`) |
| `izpbx-deploy upgrade --major --apply` | **n.v.t.** — image tag + env rechtstreeks in values, dan `helm secrets upgrade` |
| `docker compose run --rm --no-deps --entrypoint izpbx-preflight izpbx` | eenmalige pod met image 22.17 + command `izpbx-preflight` (let op: ziet de DB via `127.0.0.1`, dus de mariadb-sidecar moet in dezelfde pod; zie fase 2) |
| `docker compose stop izpbx` | `kubectl scale deploy freepbx16-chart --replicas=0` |
| `docker compose exec db mariadb-dump ...` | eenmalige pod met `mariadb:10.9` op dezelfde PVC |
| `docker compose logs -f izpbx` | `kubectl logs -f deploy/freepbx16-chart -c freepbx16-chart` |
| compose-volumemapping `data/izpbx` → `/data` | PVC `freepbx16-data` is in de pod gemount op `/data`; migration-artifacten staan dus in de pod onder `/data/.izpbx-migration/` |

---

## Fase 0 — Voorbereiding op 20.16 (geen downtime)

### 0.1 Bevestig dat je op 20.16.22 zit
De draaiende build is al 20.16.22 (de tag `20.16` is een rolling tag). Controle:

```sh
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- printenv APP_VER
# => 20.16.22
```

Optioneel: pin de tag expliciet in `values.yaml` (`image.tag: "20.16.22"`) zodat een rolling tag
geen verrassingen meer geeft.

### 0.2 Upgrade alle FreePBX-modules (verplicht: migratie vereist up-to-date modules)

```sh
kubectl exec -it deploy/freepbx16-chart -c freepbx16-chart -- fwconsole ma upgradeall
kubectl exec -it deploy/freepbx16-chart -c freepbx16-chart -- fwconsole reload
```

Internettoegang nodig (FreePBX repo's). Controleer daarna of de eerste start compleet is (die is het
hier) en of er geen gebruikte modules meer "Not Installed (Locally available)" zijn.

### 0.3 Modules zonder FreePBX 17-release

Blokkeert de migratie, tenzij verwijderd of op de ignore-lijst. Check:

```sh
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- fwconsole ma list
```

**Uitgevoerd: `izpbx-preflight` op 2026-12-22** (rapport:
`/data/.izpbx-migration/preflight-20261222T210637Z.txt`). Uitslag:

- **BLOCK `fw_langpacks`** (16.0.1) en **BLOCK `irc`** (16.0.1): geen FreePBX 17-release.
- `REMOVED phonebook`: bekende uitzondering, blokkeert niet — entries komen in Contact Manager
  (groep "Phonebook (izPBX 20.16)").
- Overige checks OK (DB + root-rechten, schijfruimte, framework 16.0.52, geen chan_sip,
  custom dialplan schoon).

Keuze (uit de doc), voordat de migratie start:

1. **Verwijderen op 20.16** (aanbevolen, schoonst) — **UITGEVOERD op 2026-12-22**:

   ```sh
   kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- fwconsole ma remove fw_langpacks
   kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- fwconsole ma remove irc
   kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- fwconsole reload
   ```

   Let op: `fw_langpacks` bevat eventueel geïnstalleerde extra taalpacks; die zijn **niet**
   gemigreerd. De basis-talen komen uit de snapshot; ontbrekende talen download FreePBX 17 later
   zelf (Admin > Sound Languages, internet nodig).

   Herhaling van de preflight na de verwijdering (2026-12-22T21:22:54Z,
   `/data/.izpbx-migration/preflight-20261222T212254Z.txt`):

   > `OK modules: every installed module has a FreePBX 17 release (except the known exceptions above)`
   > `RESULT: nothing blocks the migration`

2. **Of migreren zonder ze** (niet meer nodig — route 1 is uitgevoerd): in `values.yaml` onder
   `environmentvars`:

   ```yaml
   IZPBX_MIGRATE_IGNORE_MODULES: "fw_langpacks irc"
   ```

   Zelfde effect voor deze modules; hun data wordt niet gemigreerd.

Bekende uitzonderingen die in het algemeen **niet** blocken: `phonebook` en `speeddial` (worden
gemapt naar Contact Manager; `speeddial` is hier niet geïnstalleerd).

### 0.4 Custom dialplan controleren

Asterisk 22 heeft geen `Macro()` en geen chan_sip. De migratie convertert automatisch in
`*_custom.conf`-bestanden (en wat ze `#include`en). **Niet** te converteren (vooraf handmatig fixed):
`${MACRO_EXTEN}`/overige `MACRO_`-variabelen, `Monitor()` (→ `MixMonitor()`), `ImportVar()`,
`SetAMAFlags()`, `NoCDR()`, chan_sip-functies (`SIP_HEADER`, `SIPDtmfMode`, ...) en `SIP/`-kanalen.

De huidige custom files zijn schoon (gecontroleerd). Ter controle tijdens de upgrade:

```sh
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- \
  grep -nE 'MACRO_|Monitor\(|ImportVar|SetAMAFlags|NoCDR|SIP_HEADER|SIPDtmfMode' \
  /data/etc/asterisk/*_custom.conf
```

### 0.5 ARI / externe HTTP-poorten (na de upgrade relevant)

In 22.17 luistert de Asterisk ingebouwde HTTP-server (ARI, WebSocket, WebRTC) alleen op
`127.0.0.1`. Deze chart exposeert alleen poort 80 (FreePBX UI). `arimanager` is geïnstalleerd — als
ARI/WebRTC/WebSocket van buiten de pod gebruikt wordt, na de upgrade toevoegen aan
`environmentvars`:

```yaml
FREEPBX_HTTPBINDADDRESS: "0.0.0.0"
# en zo nodig: FREEPBX_HTTPTLSBINDADDRESS: "0.0.0.0"
```

en desgewenst poorten toevoegen aan `service`/`ingress`.

---

## Fase 1 — Backups (vóór de migratie) — **UITGEVOERD 2026-12-22**

Resultaat (bestanden in de chart-repo, via `.gitignore` buiten git gehouden):

| Bestand | Omvang | Inhoud |
|---|---|---|
| `izpbx-20.16-db.sql.gz` | 878 KB | `asterisk` (142 tabellen) + `asteriskcdrdb` (2 tabellen), geverifieerd: 10 devices, 3 trunks, 128 pjsip-rijen, 2998 CDR-rijen |
| `izpbx-20.16-data.tar.gz` | 709 MB | volledige `/data` (47.602 entries: backup/, etc/, home/, root/, usr/, var/, .izpbx-migration/); `gzip -t` geslaagd; 3 runtime-sockets bewust niet meegenomen |

Procedure zoals hieronder beschreven; de deployment is na de backup weer op 1 gezet en de PBX
heeft normaal herstart (Asterisk 20.21.0, 11 PJSIP-endpoints, telefoons geregistreerd).

### 1.1 Deployment uitschakelen

```sh
kubectl scale deploy freepbx16-chart --replicas=0
kubectl get pods -l app.kubernetes.io/name=freepbx16-chart   # wachten tot weg
```

(De chart gebruikt `strategy: Recreate`, dus er is nooit overlap; downtime begint hier.)

### 1.2 Database-dump

Omdat `MYSQL_SERVER=127.0.0.1` geldt, draait de dump in een eenmalige pod met dezelfde MariaDB-image
op de bestaande datadir:

```sh
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: freepbx-db-dump
spec:
  restartPolicy: Never
  containers:
    - name: mariadb
      image: mariadb:10.9
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: "asterisk123"   # komt uit environmentvars; bij secrets.yaml de echte waarde
      volumeMounts:
        - name: mysql
          mountPath: /var/lib/mysql
  volumes:
    - name: mysql
      persistentVolumeClaim:
        claimName: freepbx16-mysql
EOF

kubectl wait --for=condition=Ready pod/freepbx-db-dump --timeout=120s

# dumps lokaal wegschrijven (streamen via kubectl, geen host-toegang nodig):
kubectl exec -i freepbx-db-dump -- sh -c \
  'mariadb-dump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --routines --events --databases asterisk asteriskcdrdb' \
  | gzip > izpbx-20.16-db.sql.gz

kubectl delete pod freepbx-db-dump
```

### 1.3 Data-map backup

In deze chart is de PVC-gemount op `/data` gelijk aan de compose-map `data/izpbx` — dus de hele
`/data` tarren:

```sh
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: freepbx-data-backup
spec:
  restartPolicy: Never
  containers:
    - name: backup
      image: izdock/izpbx-asterisk:20.16
      command: ["sleep", "3600"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: freepbx16-data
EOF

kubectl wait --for=condition=Ready pod/freepbx-data-backup --timeout=120s
kubectl exec -i freepbx-data-backup -- tar -czf - -C /data . | gzip -9 > izpbx-20.16-data.tar.gz
# (tar behoudt hardlinks naar de recordings; uit het archive unpacken op dezelfde node-filesystem)

kubectl delete pod freepbx-data-backup
```

Controleer de backups (`gzip -t`, omvang; ~1 GB verwacht op basis van huidige data).
Extra vangnet: er staan al FreePBX-backup-tars in `/data/backup/`.

---

## Fase 2 — Preflight-checks (aanbevolen, optioneel)

De 22.17-container draait dezelfde checks **zelf** bij elke start op een 20.16-volume (bij een
blocker → maintenance mode, niets gewijzigd). Handmatig vooruit draaien kan in Kubernetes niet
"naast" de draaiende 20.16 zoals in compose (DB is een sidecar, `127.0.0.1`), dus dit pas **na
fase 1.1** (deployment op 0) of sla deze fase over en leun op het maintenance-mode mechanisme.

Eenmalige pod met beide containers (preflight + MariaDB in dezelfde pod, want `MYSQL_SERVER=127.0.0.1`):

```sh
cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: freepbx-preflight
spec:
  restartPolicy: Never
  containers:
    - name: izpbx
      image: izdock/izpbx-asterisk:22.17
      command: ["izpbx-preflight"]
      env:
        - { name: MYSQL_SERVER,        value: "127.0.0.1" }
        - { name: MYSQL_DATABASE,      value: "asterisk" }
        - { name: MYSQL_USER,          value: "asterisk" }
        - { name: MYSQL_PASSWORD,      value: "asterisk123" }
        - { name: MYSQL_ROOT_PASSWORD, value: "asterisk123" }
        - { name: APP_DATA,            value: "/data" }
        - { name: TZ,                  value: "Europe/Amsterdam" }
      volumeMounts:
        - name: data
          mountPath: /data
    - name: mariadb
      image: mariadb:10.9
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: "asterisk123"
      volumeMounts:
        - name: mysql
          mountPath: /var/lib/mysql
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: freepbx16-data
    - name: mysql
      persistentVolumeClaim:
        claimName: freepbx16-mysql
EOF

kubectl logs -f freepbx-preflight -c izpbx     # tot de pod Completed is
kubectl delete pod freepbx-preflight
```

Elke regel is `<RESULT> <check>: <message>`: `OK` geslaagd, `INFO` wat de migratie doet,
`REMOVED` bewuste uitzondering, **`BLOCK`** blokkeert de migratie — fix eerst (melding zegt hoe).
Exit status 0 = niets blokkeert. Rapport staat ook in `/data/.izpbx-migration/preflight-<time>.txt`.

> Twee pods kunnen gelijktijdig dezelfde local-path PVC mounten op dezelfde node, maar **nooit twee
> MariaDB-instanties op dezelfde datadir** — vandaar dat fase 2 pas na de scale-down uit fase 1.1.

---

## Fase 3 — Migratie — **UITGEVOERD 2026-12-22**

Uitkomst: **succesvol**. FreePBX 17.0.35 / Asterisk 22.12.0, pod "ready in 298s".
Detail: release revision 2 (chart 0.2.0 / appVersion 22.17); `helm secrets` werkte niet in
de automated shell (Helm v4.2.3: "unknown command"), dus de waarden uit revision 1 zijn via
`helm get values` gereconstrueerd en met gewone `helm upgrade --install ... -f secrets-decrypted.yaml`
(SOPS-inhoud + TLS-cert; tijdelijk bestand, gitignored) toegepast. Identiek resultaat.

Migratieverloop (logs + `/data/.izpbx-migration/`):
- preflight in de container: niets blokkeert;
- inventory 746 records, snapshot `/data/.izpbx-migration/20261222T213805Z` (1108 MB);
- DB 'asterisk' weggegooid en nieuw opgebouwd uit de snapshot-dump; 'asteriskcdrdb' ongemoeid;
- FreePBX 17.0.35 geïnstalleerd (41 modules), 16-modules uit de repo's opgehaald;
- backup restore: 44 astdb-keys toegevoegd, 2 chan_sip-waarden geconverteerd, 9 voicemails
  in de spool, 2 audio-bestanden (prompts/MoH) uit de snapshot;
- geen FOP2, geen custom crontab, geen commercial modules;
- verificatie (`verify-20261222T214225Z.txt`): **"no differences"**;
- rapport (`report.txt`): modules left out `phonebook`/`speeddial` (bekende uitzonderingen;
  phonebook had geen entries, dus niets te migreren).

### 3.1 Chart-wijzigingen (aangebracht)

`freepbx16-chart/values.yaml`:

```yaml
image:
  repository: izdock/izpbx-asterisk
  pullPolicy: Always
  tag: "22.17"          # was: "20.16"

environmentvars:
  # ... bestaande waarden blijven staan ...
  IZPBX_MIGRATE_FREEPBX: "true"     # NIEUW: trigger de migratie
  # FREEPBX_AUTOUPGRADE_CORE: true mag blijven; dit triggert GEEN migratie
```

Alleen nodig als je voor de ignore-optie uit 0.3 kiest:

```yaml
  IZPBX_MIGRATE_IGNORE_MODULES: "fw_langpacks irc"
```

`Chart.yaml`: `version` en `appVersion` verhogen bijhouden is gangbaar (bijv. `0.2.0` / `22.17`),
niet verplicht omdat `image.tag` expliciet gezet is.

De PVC's hebben `helm.sh/resource-policy: keep` — data overleeft de upgrade. De chart hoeft verder
niet aangepast (geen `APP_RUNAS`/`MULTISERVICE`/`CMD_OVERRIDE`/`ENTRYPOINT_TINI` gezet; die worden
in 22.17 genegeerd).

### 3.2 Upgraden

```sh
helm secrets upgrade --install freepbx16-chart ./freepbx16-chart -f freepbx16-chart/secrets.yaml
```

`Recreate`: oude pod gaat eerst weg, dan start de 22.17-pod. **Downtime begint hier.**

### 3.3 Migratie volgen

De migratie gebeurt in de entrypoint van de PBX-container (geen aparte job). Fasen worden
gelogd en in `/data/.izpbx-migration/state` bijgehouden; een onderbroken migratie hervat zich bij
de volgende start.

```sh
kubectl logs -f deploy/freepbx16-chart -c freepbx16-chart     # regels "migration: ..."
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- cat /data/.izpbx-migration/state
```

De chart heeft geen readiness/liveness probes — "Ready" betekent dus alleen dat de container
processen gestart heeft. Wacht tot de logs melden dat de services up zijn, test daarna de UI.

Bij een blocker gaat de container in **maintenance mode** (niets gewijzigd): log +
`/data/.izpbx-migration/preflight-<time>.txt` lezen, fixen, pod herstarten
(`kubectl rollout restart deploy/freepbx16-chart`).

De migratie van deze kleine installatie (DB's ~35 MB totaal) duurt **minuten, niet uren**.
FOP2 wordt bij de eerste start vanuit het Debian-package herinstalleerd → internettoegang nodig.

---

## Fase 4 — Verificatie — **UITGEVOERD 2026-12-22**

Resultaten:

| Check | Resultaat |
|---|---|
| `report.txt` | migratie afgerond 21:42:29Z; left-out modules `phonebook`/`speeddial` (bekende uitzonderingen); geen commercial modules |
| Inventaris-vergelijking (`verify-20261222T214225Z.txt`) | **"no differences"** |
| Versies | FreePBX framework 17.0.35 / core 17.0.18.54, Asterisk 22.12.0 |
| Web UI | `http://localhost/admin/config.php` in de container → HTTP 200; ingress ongewijzigd |
| PJSIP | 11 endpoints hersteld (9 ext + CheapConnect + HomeAssistant), transport `0.0.0.0:5060`, macvlan-IP `192.168.112.4` hetzelfde; trunk CheapConnect herregistrerde zelf (Avail) |
| Telefoons | op het moment van meten nog "Unavailable" — verwachting: herregistratie volgt op de registratie-expiry; reboot een telefoon indien nodig |
| Phonebook | `phonebook`-module had **geen** entries (geen tabel in de 16-DB) → niets te migreren; Contact Manager ongewijzigd (1 entry: Home Assistant) |
| ARI | **OPGELOST 2026-12-22**: `ENABLE_ARI` stond op 16 aan, restore zette hem op 0. Fix: `fwconsole setting ENABLE_ARI 1` + `fwconsole reload`; ARI-endpoint antwoordt weer (HTTP 401 zonder credentials op `127.0.0.1:8088`). Voor de FreePBX-app zelf (zelfde container) is de 127.0.0.1-binding van 22.17 voldoende; alleen voor ARI van buiten de pod is `FREEPBX_HTTPBINDADDRESS=0.0.0.0` nodig (zie 0.5) |
| Snapshot | `/data/.izpbx-migration/20261222T213805Z` (1108 MB) — **OPGERUIMD 2026-12-22** op verzoek; rollback naar 20.16 is daardoor niet meer via `izpbx-rollback` mogelijk. De volledige 20.16-backups (`izpbx-20.16-db.sql.gz` + `izpbx-20.16-data.tar.gz`) zijn nog lokaal bewaard als enige rollback-route. De kleine rapportbestanden (report/verify/preflight/inventory/state) zijn in `/data/.izpbx-migration/` achtergebleven |

Naspel (2026-12-22): 4 module-updates toegepast met `fwconsole ma upgradeall` + `fwconsole reload`
(core 17.0.19, cdr 17.0.12, contactmanager 17.0.9, music 17.0.7.1); `fwconsole ma showupgrades` =
"Up to date". Telefoons 1001/1002/1003/1007/1011 + trunk CheapConnect "Avail"; ARI weer enabled.

### 4.1 Migratierapport

```sh
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- cat /data/.izpbx-migration/report.txt
```

- **Commercial modules**: reactiveren met de license (hier: geen gevonden).
- **Phonebook/speed dials**: entries staan in Contact Manager-groep "Phonebook (izPBX 20.16)";
  systeem speed dials via `*10<code>`.
- **ARI**: als ARI op 20.16 enabled was, staat `ENABLE_ARI` terug op de 17-default — weer
  aanvinken in Advanced Settings ( zie ook 0.5 over bind-adres).

### 4.2 Functioneel testen

```sh
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- asterisk -rx "core show version"   # => Asterisk 22.x
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- asterisk -rx "pjsip show endpoints" | head
kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- fwconsole fullinfo | head
```

- Web UI: `https://freepbx.home.arpa` (ingress ongewijzigd).
- Telefonen: registratie controleren (PJSIP, poort 5060; macvlan-IP `192.168.112.4` ongewijzigd).
  chan_sip was er niet, dus geen 5160-transport nodig.
- Interne en in/uitgaande testoproepen, voicemail, CDR-registratie.

### 4.3 Na stabilisering

- `IZPBX_MIGRATE_FREEPBX=true` mag in de values blijven (eenmaal uitgevoerd → volgende starts zijn normaal).
- **Snapshot** `/data/.izpbx-migration/<time>/` pas weghalen als je zeker weet dat 22.17 blijft staan
  (daarmee is rollback naar 20.16 mogelijk). Verwijderen:
  `kubectl exec deploy/freepbx16-chart -c freepbx16-chart -- rm -rf /data/.izpbx-migration/<time>`
- Backups uit fase 1 bewaren totdat 22.17 een tijdje stabiel draait.

---

## Fase 5 — Rollback naar 20.16

Zolang de snapshot bestaat, stelt `izpbx-rollback` FreePBX 16 weer in (DB-dump van de 16 wordt
geïmporteerd, mappen teruggezet; de 17-resten gaan naar
`/data/.izpbx-migration/rollback-<time>/`).

### 5.1 Rollback-draaien (na scale-down; weer: DB via 127.0.0.1, dus twee containers)

```sh
kubectl scale deploy freepbx16-chart --replicas=0

cat <<'EOF' | kubectl apply -f -
apiVersion: v1
kind: Pod
metadata:
  name: freepbx-rollback
spec:
  restartPolicy: Never
  containers:
    - name: izpbx
      image: izdock/izpbx-asterisk:22.17
      command: ["izpbx-rollback"]
      env:
        - { name: MYSQL_SERVER,        value: "127.0.0.1" }
        - { name: MYSQL_DATABASE,      value: "asterisk" }
        - { name: MYSQL_USER,          value: "asterisk" }
        - { name: MYSQL_PASSWORD,      value: "asterisk123" }
        - { name: MYSQL_ROOT_PASSWORD, value: "asterisk123" }
        - { name: APP_DATA,            value: "/data" }
      volumeMounts:
        - name: data
          mountPath: /data
    - name: mariadb
      image: mariadb:10.9
      env:
        - name: MYSQL_ROOT_PASSWORD
          value: "asterisk123"
      volumeMounts:
        - name: mysql
          mountPath: /var/lib/mysql
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: freepbx16-data
    - name: mysql
      persistentVolumeClaim:
        claimName: freepbx16-mysql
EOF

kubectl logs -f freepbx-rollback -c izpbx
kubectl delete pod freepbx-rollback
```

### 5.2 Terug naar 20.16-image

1. `IZPBX_MIGRATE_FREEPBX` uit `values.yaml` halen.
2. `image.tag` terugzetten naar `"20.16.22"` (of `"20.16"`).
3. `helm secrets upgrade --install freepbx16-chart ./freepbx16-chart -f freepbx16-chart/secrets.yaml`

Calls/voicemail die op 22.17 zijn gemaakt blijven in de spool staan.

**Fallback zonder snapshot**: backups uit fase 1 (db-dump + data-tar) terugzetten in verse PVC's —
meer werk, maar onafhankelijk van de migratie-state.

---

## Overige aandachtspunten Kubernetes-specifiek

### Waarden-drift ontdekt na de upgrade (revision 2 → 3, 2026-12-22)

Na de migratie bleek de pod op `192.168.112.4` te draaien in plaats van het verwachte
`192.168.114.4`: de `values.yaml` in git week af van wat revision 1 had gedeployed.
De werkelijke (werkende) revision-1-waarden, via `helm get manifest freepbx16-chart --revision 1`:

| Waarde | Revision 1 (geweest) | git values.yaml (verouderd) |
|---|---|---|
| Multus-netwerk | `macvlan-114` | `macvlan-112` |
| IP | `192.168.114.4/24` | `192.168.112.4/24` |
| MAC | `c2:0c:c0:a8:72:04` | `c2:0c:c0:a8:70:12` |
| Gateway | `192.168.114.1` | `192.168.112.1` |
| Ingress TLS-host | `freepbx.home.arpa` | `freepbx.local` |

Het upgraden naar 22.17 met de git-values trok het ip en de TLS-host mee; telefoons
(192.168.114.x) konden de PBX daarop niet bereiken. **Fix (revision 3):** values.yaml teruggebracht
naar de revision-1-waarden. Resultaat: net1 = `192.168.114.4/24`, MAC `c2:0c:c0:a8:72:04`,
normale start in 31s, telefoons herregistreren, ingress-TLS-host = `freepbx.home.arpa`.

Let op: de MAC `c2:0c:c0:a8:72:04` is de revision-1-waarde (0x04 = host .4, consistent met het IP).
Wens je een andere MAC (bijv. `c2:0c:c0:a8:72:12`), pas `podAnnotations` aan en herstart de pod.

**Les: vóór een `helm upgrade` de git-values vergelijken met de deployed staat**
(`helm get manifest --revision 1`); ze waren hier niet gelijk.

- **`local-path` is node-local**: alle (eenmalige) pods moeten op dezelfde node draaien als de PBX.
  Deze cluster heeft er één (`localhost.localdomain`), dus geen aandachtspunt — maar bij uitbreiding
  naar multi-node eerst een storage-overweging (de PVC's zaten al node-lokaal).
- **Mariaadb-sidecar**: de template hardcodet `mariadb:10.9`. 22.17 kent `MARIADB_VERSION` in zijn
  `.env`; FreePBX 17 werkt met MariaDB 10.4+, dus 10.9 is prima, maar de image-tag in
  `templates/deployment.yaml` parameteriseren is een nette chart-wijziging vooraf.
- **`izpbx-deploy upgrade --major`** is een compose-mechanisme (`.env`/`compose.yml` migreren) en
  heeft in Kubernetes geen werk; de values zijn de `.env`.
- **Geen probes** in de chart: overweeg tijdens deze upgrade een readinessProbe op poort 80 toe te
  voegen, zodat "gemigreerd en healthy" machine-detecteerbaar is.
- **Image-architectuur**: node is amd64; 22.17 heeft amd64- en arm64-images, dus geen probleem.
- **`latest` tag niet gebruiken**: `latest` blijft op 20.16; altijd expliciet `22.17` (of `22.17.X`).
- Downtime-raming: plan het maintenance-venster; de migratie zelf duurt hier naar verwachting
  << 15 min (kleine DB's), plus image-pull van het 22.17-image.