# Beveiligingscheck: de machine waar Ollama draait

Checklist voor de Windows-pc met Ollama, Docker (Open WebUI, n8n, Qdrant) en de
GPU (RTX 5080), bedoeld voor gebruik binnen MBO-onderwijs. Doel: veilig genoeg
voor gebruik door studenten en collega's, zonder lek naar internet van
privacygevoelige data (no-cloud-eis).

Stand: 2026-12-09. Nog niet uitgevoerd — eerst doorlopen en per punt afvinken.

---

## 1. Accounts & besturingssysteem

Grootste risico: `abusa` staat via Autologon permanent ingelogd (zie
`docs/ollama-gedeelde-setup-windows.md`). Wie fysiek bij de pc kan, heeft dan
een ingelogde sessie zonder wachtwoord.

| # | Actie | Status |
|---|---|---|
| 1 | BIOS/UEFI-wachtwoord instellen, boot-volgorde vastzetten (geen USB-boot) | Open |
| 2 | BitLocker aanzetten op de systeemschijf | Open |
| 3 | `abusa` als standaardgebruiker laten draaien i.p.v. lokale admin (Docker Desktop heeft alleen lidmaatschap van groep `docker-users` nodig; Ollama per-gebruiker install heeft geen admin nodig) | Open |
| 4 | Sterk, uniek wachtwoord voor `abusa` (telt bij reset/herstel, ook al logt Autologon automatisch in) | Open |
| 5 | Windows Update actief; zonder winget via Windows Update direct of de `PSWindowsUpdate`-module | Open |
| 6 | Microsoft Defender real-time protection + definitie-updates aan controleren (`Get-MpComputerStatus`) | Open |
| 7 | Netwerkprofiel van elke adapter controleren: bekabeld naar school = Public/Guest (al zo); nieuwe NIC voor AI-lokaal-wifi niet per ongeluk op Private met bestandsdeling | Open |

## 2. Netwerk-scheiding (AI-lokaal-wifi-plan)

Zie `docs/ollama-gedeelde-setup-windows.md` voor de achtergrond (Plan B: eigen
wifi-router op tweede netwerkadapter, los van het schoolnetwerk). Dit is het
punt met de meeste impact zodra studenten verbinden.

| # | Actie | Status |
|---|---|---|
| 1 | Eerst overleg met de netwerkbeheerder (rogue AP-beleid) voordat de router wordt aangesloten | Open |
| 2 | Geen bridging tussen de twee netwerkadapters: Internet Connection Sharing (ICS) uit, geen handmatige netwerkbrug — anders lekt schoolverkeer naar het AI-wifi en omgekeerd | Open |
| 3 | Router zonder WAN-uplink: bevestigen dat de WAN-poort niet is aangesloten | Open |
| 4 | Client/AP-isolatie aanzetten op de router, indien ondersteund, zodat studentapparaten elkaar niet bereiken, alleen de server | Open |
| 5 | Standaard admin-inloggegevens van de router wijzigen; eigen WPA2/3-wifiwachtwoord, niet hergebruikt | Open |
| 6 | Controleren dat er geen firewallregel open staat voor **11434** (Ollama) naast de regel voor 3000 (Open WebUI) — anders omzeilt iedereen op het wifi het accountbeheer/rollen van Open WebUI: `Get-NetFirewallRule \| Where DisplayName -like "*Ollama*"` | Open |
| 7 | Controleren dat Ollama alleen op `127.0.0.1` luistert, niet op `0.0.0.0`: `netstat -an \| findstr 11434`. `OLLAMA_HOST` niet op `0.0.0.0` zetten — Open WebUI bereikt Ollama al via `host.docker.internal` | Open |

## 3. Docker-containers

| # | Punt | Stand |
|---|---|---|
| 1 | `n8n` (5678) en `qdrant` (6333) gebonden aan `127.0.0.1` | Klaar (zie `docker-compose.yml`) |
| 2 | `CORS_ALLOW_ORIGIN` bevat nog een vaste ngrok-origin uit de collega-test (`docs/examencoach-ngrok-collega-test.md`) | Open — opruimen zolang er geen tunnel actief is |
| 3 | Code interpreter staat aan voor gebruikers (uit eigen audit in `docs/examencoach-ngrok-collega-test.md`). Controleren of dit serverside in de container draait of alleen clientside (Pyodide/browser-sandbox); bij serverside uitzetten voor studentengroepen tenzij er een expliciet lesdoel is | Open |
| 4 | Periodiek `docker compose pull && docker compose up -d` voor image-updates (Open WebUI, n8n, Qdrant) — geen winget, dus geen automatische patching van de containers | Open |
| 5 | Qdrant zonder API-key is acceptabel zolang het op `127.0.0.1` blijft; niet exposen op het AI-wifi-netwerk | Bewaken |

## 4. Open WebUI (accounts/rollen)

Grotendeels al goed volgens `docs/examencoach-ngrok-collega-test.md`, blijvend
bewaken:

| # | Punt | Stand |
|---|---|---|
| 1 | Registratie uit (`enable_signup: False`) | Klaar |
| 2 | Sterke, unieke wachtwoorden voor `a.saebu`, `student`, `bezoeker` | Bewaken |
| 3 | Geen tweede admin-account | Bewaken |
| 4 | Model- en collectierechten per groep (uncensored/abliterated-model afgeschermd van studenten) | Klaar — controleren bij elk nieuw model |
| 5 | Tunnels (ngrok) nooit onbeheerd laten openstaan; na elke test accounts/wachtwoorden weer dichtzetten zoals in de afrondingschecklist van `docs/examencoach-ngrok-collega-test.md` | Bewaken |

## 5. Fysiek & herstel

| # | Actie | Status |
|---|---|---|
| 1 | Kabelslot/afgesloten ruimte voor de GPU-machine (diefstalgevoelig) | Open |
| 2 | `backups/` (Open WebUI-instellingen, al buiten git) ook op een andere schijf/locatie dan het Docker-volume bewaren | Open |

---

## Prioriteit

Als er maar drie punten tegelijk worden opgepakt: BitLocker + BIOS-wachtwoord
(Autologon-risico, §1.1–1.2), de bridging-check voor het AI-wifi-plan (§2.2),
en bevestigen dat poort 11434 niet buiten localhost bereikbaar is (§2.6–2.7).
