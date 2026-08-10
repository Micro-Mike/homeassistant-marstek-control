# Home Assistant: Marstek Leistungsdifferenz & Virtual CT

Diese Konfiguration steuert einen virtuellen "CT-Klemmen"-Sensor für eine
Marstek-Batterie (Nulleinspeisung / Zwangsladen / Nur-Laden-Modus) basierend
auf zwei Shelly-Leistungsmessern (Pro 3EM und PM Mini). Zusätzlich gibt es
eine Automation, die bei größeren Messabweichungen zwischen beiden Shellys
automatisch umschaltet – mit einer 5-Sekunden-Entprellung, damit der Schalter
nicht "flattert".

## Warum das Ganze?

Manche Wechselrichter/Batteriesysteme (hier: Marstek) erwarten einen
Leistungswert von einem realen CT-Sensor ("Current Transformer") am
Hausanschluss. Dieses Setup erzeugt diesen Wert virtuell aus zwei
Shelly-Messgeräten und kombiniert ihn mit einer Modus-Logik
(Nulleinspeisung, Zwangsladen, Nur Laden), um das Ladeverhalten der Batterie
gezielt zu steuern.

## Voraussetzungen

Diese Konfiguration setzt folgende Entitäten voraus, die bei dir bereits
existieren müssen (Namen ggf. an deine Installation anpassen):

| Entity | Typ | Zweck |
|---|---|---|
| `sensor.shelly_pro_3em_gesamtleistung_echtzeit` | Sensor | Echtzeit-Gesamtleistung am Hausanschluss (Shelly Pro 3EM) |
| `sensor.shelly_pm_mini_gesamtleistung_echtzeit` | Sensor | Echtzeit-Leistung der Batterie (Shelly PM Mini) |
| `input_select.marstek_modus` | Helper | Betriebsmodus: `Idle`, `Zwangsladen`, `Nur Laden`, oder Standard (Nulleinspeisung) |
| `input_number.marstek_ladewert` | Helper | Ziel-Ladeleistung in Watt für den Modus "Zwangsladen" |
| `input_boolean.leistungsdifferenz_schalter` | Helper | Wird von der Automation gesetzt, steuert im Modus "Nur Laden" welcher Sensor verwendet wird |
| `timer.leistungsdifferenz_sperre` | Helper | 5-Sekunden-Sperrtimer, verhindert schnelles Hin- und Herschalten |
| `input_number.marstek_wirkungsgrad` | Helper | Round-Trip-Wirkungsgrad der Batterie als Faktor (z. B. 0.85) |
| `input_number.marstek_verschleiss_ct_kwh` | Helper | Kalkulatorischer Verschleißaufschlag pro kWh in ct |
| `input_number.marstek_grenzpreis` | Helper | Wird berechnet: Mindest-Entladepreis, ab dem sich Entladen lohnt |
| `input_datetime.marstek_ladefenster_start` | Helper | Wird berechnet: Start des günstigsten 2h-Ladefensters |
| `input_datetime.marstek_ladefenster_ende` | Helper | Wird berechnet: Ende des günstigsten 2h-Ladefensters |
| `input_boolean.marstek_ladung_erledigt` | Helper | Wird täglich um 20:00 Uhr zurückgesetzt, Flag für „im Ladefenster bereits geladen“ |
| `sensor.epex_spot_data_total_price` | Sensor | Aktueller Strompreis (ct/kWh) aus der `epex_spot`-Integration |
| `sensor.marstek_venuse_3_0_state_of_charge` | Sensor | State of Charge (SoC) der Marstek-Batterie in % |

> **Zusätzliche Integration nötig:** Für die Ladefenster-Berechnung wird die
> Custom-Integration [`epex_spot`](https://github.com/mampfes/ha_epex_spot)
> benötigt (Action `epex_spot.get_lowest_price_interval`). Diese ist nicht
> Teil dieses Repos und muss separat über HACS installiert und konfiguriert
> werden.

## Ordnerstruktur

```
.
├── sensors/
│   └── marstek_virtual_ct.yaml       # Virtueller CT-Sensor mit Modus-Logik
├── automations/
│   ├── leistungsdifferenz_automation.yaml  # Schaltet den Boolean-Helper anhand der Leistungsdifferenz
│   ├── ladefenster_grenzpreis_automation.yaml  # Berechnet täglich Ladefenster & Grenzpreis
│   └── zustandssteuerung_automation.yaml   # Wählt alle 5 Min. den passenden Marstek-Modus (SoC/Preis/Ladefenster)
├── helpers/
│   ├── timer_helper.yaml             # Definition des Sperrtimers
│   └── input_helpers_example.yaml    # Alle input_select/input_number/input_datetime/input_boolean als YAML
└── README.md
```

## Installation

### 1. Helper anlegen

Am einfachsten über die UI: **Einstellungen → Geräte & Dienste → Helfer**

- `input_select.marstek_modus` mit den Optionen `Idle`, `Zwangsladen`, `Nur Laden` (und optional weiteren)
- `input_number.marstek_ladewert` (z. B. Min 0, Max 5000, Einheit W)
- `input_boolean.leistungsdifferenz_schalter`

Der Timer lässt sich aktuell nur per YAML anlegen (in `configuration.yaml`):

```yaml
timer: !include helpers/timer_helper.yaml
```

### 2. Sensor einbinden

In `configuration.yaml`:

```yaml
template: !include sensors/marstek_virtual_ct.yaml
```

> Falls du bereits einen `template:`-Block hast, füge den Inhalt der Datei
> stattdessen als weiteren Listeneintrag darin ein.

### 3. Automation einbinden

Entweder über die UI importieren (Automation → Drei-Punkte-Menü →
"In YAML bearbeiten" → Inhalt von `automations/leistungsdifferenz_automation.yaml`
einfügen), oder klassisch per `!include_dir_merge_list automations/` in
`configuration.yaml`, falls du deine Automationen bereits so organisierst.

### 4. Home Assistant neu starten / Config prüfen

**Entwicklerwerkzeuge → YAML → Konfiguration prüfen**, danach neu starten
oder die betroffenen Bereiche neu laden.

## Funktionsweise

### Virtueller CT-Sensor (`sensor.marstek_virtual_ct`)

Je nach `input_select.marstek_modus`:

- **Idle**: Immer 0 W (über den PM-Mini-Wert geglättet)
- **Zwangsladen**: Erste 5 Sekunden nach Moduswechsel wird auf 0 W abgebremst,
  danach wird mit fester Leistung (`input_number.marstek_ladewert`) geladen
- **Nur Laden**: Erste 5 Sekunden nach Moduswechsel wird der PM-Mini-Wert
  ausgegeben. Danach entscheidet `input_boolean.leistungsdifferenz_schalter`:
  EIN → Pro-3EM-Wert, AUS → PM-Mini-Wert
- **Alle anderen Fälle (Standard)**: Nulleinspeisung, 1:1 Wert vom Pro 3EM

### Automation (Leistungsdifferenz)

Bei jeder Änderung von `sensor.shelly_pro_3em_gesamtleistung_echtzeit` wird
die Differenz zum PM-Mini-Wert berechnet:

- **Differenz ≥ 30 W** und der Sperrtimer läuft **nicht**: Schalter → EIN
- **Differenz < 30 W** (oder Sperrtimer läuft noch): Schalter → AUS, Sperrtimer
  wird (neu) auf 5 Sekunden gestartet

Das verhindert, dass der Schalter bei kurzen Messschwankungen ständig
zwischen EIN/AUS hin- und herspringt.

### Automation (Ladefenster & Grenzpreis)

Läuft jeden Tag um **20:00 Uhr** und macht Folgendes:

1. Setzt `input_boolean.marstek_ladung_erledigt` zurück auf AUS (neuer Tag, neue Entscheidung).
2. Fragt über die `epex_spot`-Integration das günstigste zusammenhängende
   **2-Stunden-Fenster** der kommenden Strompreise ab (`earliest_start_post: 0`
   bedeutet: ab sofort, keine Wartezeit).
3. Berechnet daraus den **Grenzpreis** in ct/kWh, ab dem sich ein Entladen der
   Batterie lohnt:
   ```
   Grenzpreis = (Einkaufspreis_ct_kwh / Wirkungsgrad) + Verschleißaufschlag
   ```
   Der Wirkungsgrad (`input_number.marstek_wirkungsgrad`, z. B. `0.85`)
   berücksichtigt Lade-/Entladeverluste; der Verschleißaufschlag
   (`input_number.marstek_verschleiss_ct_kwh`) bildet die kalkulatorische
   Abnutzung pro Zyklus ab.
4. Schreibt Start und Ende des gefundenen Ladefensters in
   `input_datetime.marstek_ladefenster_start` bzw. `..._ende`.

Diese Werte (`marstek_grenzpreis`, `marstek_ladefenster_start/ende`) können
dann von weiteren, hier nicht enthaltenen Automationen genutzt werden, um das
eigentliche Laden zum günstigsten Zeitpunkt auszulösen bzw. das Entladen erst
oberhalb des Grenzpreises zuzulassen.

### Automation (Zustandssteuerung)

Läuft **alle 5 Minuten** sowie bei jeder Änderung von Strompreis oder SoC und
wählt den passenden Wert für `input_select.marstek_modus`. Die Priorität der
Regeln (von oben nach unten, erste zutreffende Regel gewinnt):

1. **SoC ≥ 100 % und heute noch nicht als "erledigt" markiert** → Modus
   `Nur Laden` setzen und `input_boolean.marstek_ladung_erledigt` auf EIN
   (damit an diesem Tag nicht erneut zwangsweise geladen wird).
2. **Es wird bereits zwangsgeladen, Ladung ist noch nicht erledigt, SoC < 100 %**
   → nichts tun (laufendes Zwangsladen nicht unterbrechen).
3. **Das berechnete Ladefenster läuft gerade, Ladung noch nicht erledigt,
   SoC < 100 %** → Modus `Zwangsladen` setzen. Der Fensterstart wird dabei
   dynamisch nach hinten verschoben (`adjusted_start`), falls für den
   restlichen SoC weniger als die vollen 2 Stunden benötigt werden – so wird
   nicht länger geladen als nötig, sondern näher am günstigsten Preiskern
   des Fensters.
4. **Aktueller Preis unter dem Grenzpreis** → Modus `Nur Laden` (opportunistisches
   Laden außerhalb des festen Fensters, wenn der Strom gerade ohnehin günstig ist).
5. **Aktueller Preis über/gleich dem Grenzpreis** → Modus `Nulleinspeisung`
   (Standardbetrieb, kein aktives Laden).

Damit spielen alle drei Automationen zusammen: Die Ladefenster-Automation
liefert einmal täglich die Rahmendaten (wann ist Strom am günstigsten, ab
welchem Preis lohnt sich Entladen), die Zustandssteuerung trifft darauf
basierend im 5-Minuten-Takt die eigentliche Moduswahl, und der virtuelle
CT-Sensor setzt den gewählten Modus in eine konkrete Leistungsvorgabe für die
Batterie um.

## Anpassung an eigene Sensoren

Falls du andere Shelly-Modelle oder andere Entity-Namen verwendest, musst du
die Entity-IDs in allen drei Dateien entsprechend ersetzen (Suchen & Ersetzen
reicht in der Regel aus).

## Lizenz

Nutzung, Anpassung und Weiterverbreitung frei möglich (MIT-artig, siehe
`LICENSE`). Feedback und Pull Requests willkommen.
