# UltimatePower Card

[English](README.md) · [Česky](README.cs.md) · **Deutsch**

[![SolarML pilot](https://img.shields.io/badge/SolarML-Pilotprogramm-F7B500.svg)](https://solarml.cz/de/pilot?utm_source=github&utm_medium=readme&utm_campaign=ultimatepower)

Eine Dashboard-Karte für Home Assistant, die zeigt, wohin deine Energie gerade fließt: Solarproduktion, Hausverbrauch, Batterien und Netz, mit animierten Flüssen und einer Energiebilanz, in der du zurückblättern kannst. Das Layout orientiert sich am Energiemonitor von Loxone.

<p>
  <img src="https://raw.githubusercontent.com/Developer089/UltimatePower-Card/main/docs/images/preview-dark-en.png" width="380" alt="Karte im dunklen Design: Die Solarproduktion versorgt Haus, Batterien und Netz">
  <img src="https://raw.githubusercontent.com/Developer089/UltimatePower-Card/main/docs/images/preview-light-en.png" width="380" alt="Karte im hellen Design: Am Abend versorgen Batterien und Netz das Haus">
</p>

Die Screenshots zeigen Demodaten.

> **Status:** frühe Entwicklung (v0.x). Optionen können sich vor der ersten stabilen Version noch ändern.

## Funktionen

- **Vier Hauptknoten um eine zentrale Mitte:** Produktion, Verbrauch, Batterie und Netz. Die Karte passt in eine Dashboard-Spalte.
- **Beliebig viele PV-Strings, Batterien und Verbraucher.** Die Strings stehen in einer Reihe über der Produktion, Batterien (mit Ladestandsring) und Verbraucher hängen unter ihrem Knoten.
- **Farben mit fester Bedeutung:** Grün ist deine eigene Energie (Produktion, Batterie, Einspeisung), Orange sind Verbrauch und Netzbezug. Inaktive Knoten werden grau.
- **Animierter Fluss:** Punkte laufen von der Quelle zum Verbraucher und werden mit steigender Leistung deutlich schneller. Ein Knoten, der Energie liefert, pulsiert nach außen, ein Knoten, der Energie bezieht, pulsiert nach innen.
- **Kein Hausverbrauchssensor nötig:** Die Hauslast wird aus PV, Netz und Batterie berechnet. Was deine aufgelisteten Verbraucher nicht abdecken, wird als „Sonstige" angezeigt.
- **Energiebilanz:** Produktion, Verbrauch, Netzbezug und Einspeisung, Autarkie und Eigenverbrauch pro Tag, Woche, Monat oder Jahr. Mit den Pfeilen oder per Wischen über das Diagramm blätterst du in die Vergangenheit. Der Bereich lässt sich ausschalten.
- **Batterien auf zwei Arten:** ein Leistungssensor mit Vorzeichen oder getrennte Sensoren für Laden und Entladen.
- Ein Klick auf einen Knoten öffnet dessen Detailansicht in Home Assistant. Deutsche, englische und tschechische Beschriftungen, helles und dunkles Design.

Noch nicht verfügbar: visueller Konfigurationseditor, eigene Farben und Icons.

## Intelligentere Steuerung mit SolarML (Pilotprogramm)

SolarML ist ein Add-on für Home Assistant, das Batterie, Wechselrichter, Wallbox und Warmwasserbereitung anhand von PV-Prognose, Hausverbrauch und Strompreisen plant und steuert. Es hat eine eigene Ansicht für Energieflüsse und Statistiken und braucht diese Karte daher nicht; die Karte ist für alle, die eine ähnliche Übersicht direkt auf einem Home-Assistant-Dashboard möchten. Beide sind voneinander unabhängig, und die Karte bleibt auch ohne SolarML voll nutzbar.

Wir suchen Pilottester mit PV-Anlage und Home Assistant. **[Am Pilotprogramm teilnehmen →](https://solarml.cz/de/pilot?utm_source=github&utm_medium=readme&utm_campaign=ultimatepower)**

## Installation

### HACS

[![Dieses Repository in HACS öffnen](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=Developer089&repository=UltimatePower-Card&category=plugin)

Der Button öffnet das Repository in HACS auf deinem Home Assistant. Oder füge es von Hand hinzu:

1. HACS → **⋮** → **Benutzerdefinierte Repositories**.
2. Füge `Developer089/UltimatePower-Card` mit dem Typ **Dashboard** hinzu (in älteren HACS-Versionen *Lovelace*).
3. Suche **UltimatePower Card**, lade sie herunter und lade den Browser neu.

### Manuell

1. Lade `ultimate-power-card.js` vom [neuesten Release](https://github.com/Developer089/UltimatePower-Card/releases) herunter.
2. Kopiere die Datei nach `/config/www/ultimate-power-card/`.
3. Füge eine Dashboard-Ressource hinzu: `/local/ultimate-power-card/ultimate-power-card.js`, Typ **JavaScript-Modul**.

## Konfiguration

Die Karte wird in YAML konfiguriert. Nur `grid_entity` ist Pflicht.

```yaml
type: custom:ultimate-power-card
name: Energie
grid_entity: sensor.netzleistung

pv_strings:
  - { power_entity: sensor.pv_ost, name: Ost }
  - { power_entity: sensor.pv_west, name: West }

batteries:
  # ein Sensor mit Vorzeichen: positiv = Entladen
  - power_entity: sensor.batterie_1_leistung
    soc_entity: sensor.batterie_1_soc
    name: Batterie 1
  # oder zwei Sensoren, die beide immer positiv sind
  - charge_entity: sensor.batterie_2_ladeleistung
    discharge_entity: sensor.batterie_2_entladeleistung
    soc_entity: sensor.batterie_2_soc
    name: Batterie 2

appliances:
  - { power_entity: sensor.wallbox_leistung, name: Wallbox }
  - { power_entity: sensor.waermepumpe_leistung, name: Wärmepumpe }
  - { power_entity: sensor.boiler_leistung, name: Boiler }
```

### Vorzeichen

- **Netz:** positiv = Bezug, negativ = Einspeisung. Nutze `grid_invert: true`, wenn dein Zähler es andersherum meldet, oder `grid_export_entity`, wenn Bezug und Einspeisung zwei getrennte Sensoren sind.
- **Batterie:** positiv = Entladen, negativ = Laden. Nutze `invert: true` bei einer Batterie, deren Sensor das umgekehrte Vorzeichen hat.
- **Hauslast** wird nicht aus einem Sensor gelesen. Sie ergibt sich aus `PV + Netz + Batterie` und stimmt deshalb nur, wenn alle drei konfiguriert sind.

Leistungssensoren dürfen in W oder kW angegeben sein.

### Optionen

| Option | Standard | Bedeutung |
|---|---|---|
| `grid_entity` | Pflicht | Netzleistung. Positiv = Bezug, negativ = Einspeisung. |
| `grid_export_entity` | – | Nur, wenn Bezug und Einspeisung zwei getrennte, immer positive Sensoren sind. |
| `grid_invert` | `false` | Setzen, wenn der Netzsensor die Einspeisung positiv meldet. |
| `pv_strings[]` | – | `power_entity`, optional `name`. |
| `pv_total_entity` | Summe der Strings | Gesamte PV-Leistung, falls du einen eigenen Sensor dafür hast. |
| `batteries[]` | – | `soc_entity`, optional `name`, und die Leistung entweder als ein Sensor mit Vorzeichen `power_entity` (positiv = Entladen, `invert` kehrt es um) oder als zwei immer positive Sensoren `charge_entity` + `discharge_entity`. |
| `battery_total_entity`, `battery_invert` | Summe der Batterien | Gesamtleistung der Batterien und der Schalter für ihr Vorzeichen. |
| `battery_charge_entity`, `battery_discharge_entity` | – | Gesamtleistung der Batterien als zwei immer positive Sensoren. |
| `appliances[]` | – | `name`, `power_entity`, optional `on_threshold_w`. Mit `children` (eine Liste derselben Form) wird der Eintrag zu einer Gruppe; `collapsed: true` startet sie eingeklappt. Siehe [Gerätegruppen](#gerätegruppen). |
| `show_other` | `true` | Den berechneten Rest der Hauslast anzeigen. |
| `update_interval` | `1` | Wie oft die Karte Live-Werte neu zeichnet, in Sekunden (1–20). Sensoren werden nicht häufiger gelesen, als sie selbst melden. |
| `animation` | `auto` | `auto`: Wenn das System reduzierte Bewegung verlangt, bewegen sich nur die kleinen Flusspunkte (sie zeigen die Energierichtung), der große Punkt und die pulsierenden Ringe werden ausgeblendet. `always` animiert alles unabhängig davon, `off` schaltet die Animation aus. |
| `animation_speed` | `1` | Multiplikator für die Flussgeschwindigkeit. |
| `max_power` | `10000` | Leistung (W), bei der der Fluss die volle Geschwindigkeit erreicht. |
| `show_w_not_kw` | `false` | Immer Watt anzeigen. |
| `show_statistics` | `true` | Den Bereich mit der Energiebilanz anzeigen. |
| `statistics` | Energie-Dashboard | Die Energiesensoren überschreiben: `pv`, `grid_import`, `grid_export`, `battery_charge`, `battery_discharge` (jeweils eine ID oder eine Liste). |
| `statistics.max_power_kw` | `100` | Höchste Leistung, die deine Anlage tatsächlich erreichen kann, zum Beispiel der Hauptschalter des Hauses. Eine Statistikzeile mit mehr Energie, als diese Leistung im abgedeckten Zeitraum liefern könnte, ist ein Zählersprung (der Zähler fiel auf null und kam zurück) und wird weggelassen; die Karte zeigt an, wie viele sie übersprungen hat. |

### Gerätegruppen

<p align="center">
  <img src="https://raw.githubusercontent.com/Developer089/UltimatePower-Card/main/docs/images/groups-dark-en.png" width="380" alt="Verbraucher in Gruppen unterhalb des Hauses">
</p>

Verbraucher lassen sich verschachteln, zum Beispiel Hauptzähler → Wohnung → ihre Verbraucher. Gib einem Eintrag `children`, dann wird er zur Gruppe. Ein Klick auf die Gruppe blendet ihre Untereinträge aus oder ein.

```yaml
appliances:
  - name: Erdgeschoss
    power_entity: sensor.erdgeschoss_leistung      # Unterzähler der Wohnung
    children:
      - { name: Waschmaschine, power_entity: sensor.eg_waschmaschine_leistung }
      - { name: Trockner, power_entity: sensor.eg_trockner_leistung }
  - name: Obergeschoss
    collapsed: true                                 # eingeklappt, bis man klickt
    children:                                       # kein Unterzähler: die Gruppe zeigt die Summe
      - { name: Waschmaschine, power_entity: sensor.og_waschmaschine_leistung }
      - { name: Trockner, power_entity: sensor.og_trockner_leistung }
  - { name: Wärmepumpe, power_entity: sensor.waermepumpe_leistung }
```

Eine Gruppe mit eigener `power_entity` zeigt diesen Sensor; ohne zeigt sie die Summe ihrer Untereinträge. „Sonstige" am Ende ist die Hauslast minus die Einträge der obersten Ebene, deshalb dürfen Untereinträge nicht noch einmal auf der obersten Ebene aufgeführt werden.

### Energiebilanz

Die Bilanz liest die Langzeitstatistiken von Home Assistant, also dieselben Daten wie das Energie-Dashboard. Standardmäßig nimmt die Karte die im Energie-Dashboard eingerichteten Solar-, Netz- und Batteriesensoren, richte es deshalb zuerst ein. Für andere Sensoren führst du sie unter `statistics` auf; es müssen Energiesensoren (kWh) mit `state_class: total_increasing` sein.

## Entwicklung

```bash
npm install
npm run watch     # baut beim Speichern neu nach dist/
```

Kopiere `dist/ultimate-power-card.js` nach `/config/www/` eines Home Assistant zum Entwickeln.

## Lizenz

Apache License 2.0 – siehe [LICENSE](LICENSE).