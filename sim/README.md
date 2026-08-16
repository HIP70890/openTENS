# Simulation der Boost-Stufe

Netzliste: [`boost_stage.cir`](boost_stage.cir) · Ausführen mit `ngspice -b boost_stage.cir`

## Zweck

Quantifizierung der Abweichung zwischen der von der Firmware angeforderten
Boost-PWM-Frequenz (25 kHz) und der auf dem AVR-Ziel real erzeugten Frequenz
(rund 977 Hz), **bevor** Hardware beschafft oder in Betrieb genommen wird.

Die Firmware fordert in `boostConfig_t::boostFreqHz` 25 kHz an. Auf dem in
`platformio.ini` konfigurierten Ziel (Arduino Nano, `boostPin = 6` an Timer0)
liefert `analogWrite()` jedoch `F_CPU / (64 · 256)` = 976,6 Hz. Die Firmware
dokumentiert das per `#warning` und passt ihre interne Zeitrechnung an — der
Leistungspfad wird aber unverändert weiterbetrieben.

## Topologie

Die Schaltung wurde **aus dem Schaltplan hergeleitet, nicht angenommen**. Die
`.epro`-Datei ist ein ZIP-Container mit zeilenweisem JSON; aus `COMPONENT`-,
`ATTR`-, `WIRE`- und `PIN`-Records lassen sich Bauteilpositionen,
Symbol-Pinkoordinaten und Verdrahtung rekonstruieren und daraus die Netze
ableiten.

Quelle: `hardware_PCB/easyEDApro_Project/*.epro` →
`SHEET/3836d97042464e61a6fa08d117deb2a4/1.esch`

| Netz | Verbindung | Bedeutung |
|---|---|---|
| N2 | `L1.1 – Q2.C – D1.A` | Schaltknoten |
| N5 | `D1.K – C1.2 – Q3.E – Q10.E` | HV-Schiene, speist die H-Brücke |
| N1 | `R1.2 – C2.2 – Q2.B` | Basisknoten |
| N3 | `R1.1 – C2.1` | C2 liegt parallel zu R1 (Speed-up-Kondensator) |

Klassischer BJT-Boost-Wandler. Ergänzend verifiziert: Der TVS **D6 (SMF100CA)
liegt nicht auf der HV-Schiene**, sondern über dem Elektrodenausgang `OUT` — er
begrenzt die Zwischenkreisspannung also nicht.

> **Methodenhinweis:** Der JSON-Export trägt nur die Widerstandswerte. Die Werte
> von L1, C1 und C2 stehen ausschließlich in der gerenderten Schaltplangrafik
> `images/AC_TENS_version2_Schematic.png`. Für Bauteilwerte sind JSON und Grafik
> zusammen auszuwerten — die JSON allein ist unvollständig.

## Bauteile und Betriebsspannung

Die Speisung heißt im Schaltplan **`VCC`, nicht Batterie**; der `BAT`-Header ist
nur ein Einspeisepunkt. `hardware_PCB/README.md` spezifiziert
`VCC_3V3 | 系统供电输入 | 3.3V~5V`. Simuliert wird mit **5,0 V** als ungünstigstem
Fall innerhalb dieses Bereichs.

| Ref | Teil | Wert | Quelle |
|---|---|---|---|
| L1 | Symbol SDFL1608S100KTF (LCSC C1035) | **330 µH** | Schaltplan-Annotation |
| Q2 | MMBT5551 (LCSC C511877) | NPN, 160 V, **600 mA max** | Bestellnummer |
| D1 | 1N4007 | 1000 V / 1 A Netzgleichrichter | Schaltplan |
| C1 | Murata GRM31CC72A475KE11L | 4,7 µF / 100 V / 1206 | Bestellnummer |
| C2 | – | 1 nF | Schaltplan-Annotation |
| R1 | – | 1 kΩ | Schaltplan |

### Offener Widerspruch bei L1

Die Schaltplan-Beschriftung nennt **330 µH**, die Bestellnummer des Symbols
lautet jedoch **SDFL1608S100KTF** — nach Sunlord-Codierung bedeutet `100K`
10 µH in Bauform 0603. Zwischen Annotation und Bauteilnummer liegt ein Faktor
33. Eine 0603-Ferritdrossel mit 330 µH ist zudem physikalisch unplausibel.
Der Widerspruch ist gegen die bestückte Platine zu klären; die Simulation folgt
der Annotation.

### Weiterhin unbelegt

- `LDCR = 0,5 Ω` — Gleichstromwiderstand von L1, gegen Datenblatt zu prüfen.
- **Keine Sättigungsmodellierung von L1**, **kein DC-Bias-Derating von C1.**
  Beide Auslassungen machen das Ergebnis optimistisch; real dürfte es
  schlechter aussehen.

## Ergebnisse

Burst aus 24 Perioden (`boostUnitsPerLevel · level` = 8 · 3, `level = 3` aus dem
mitgelieferten `main.cpp`), Duty 75 %, Leerlauf, VCC = 5 V.

| Kennzahl | 25 kHz (angefordert) | 977 Hz (real auf AVR) | Grenzwert |
|---|---|---|---|
| Einschaltzeit je Periode | 30 µs | 768 µs | – |
| Spitzenstrom durch Q2 | **2,17 A** | 0,32 A | 0,6 A (MMBT5551) |
| HV nach 24 Perioden | 13,4 V | 15,3 V | – |
| HV nach 40 ms Dauerbetrieb | **52,7 V** | 17,7 V | ±50 V (SAFETY_NOTICE) |
| HV nach 300 ms Dauerbetrieb | – | 33,3 V | ±50 V |

### Das Ergebnis kehrt die ursprüngliche Erwartung um

Erwartet worden war, dass die zu niedrige Frequenz den gefährlicheren Fall
darstellt. Das Gegenteil trifft zu:

- Bei **977 Hz** ist die Sperrzeit mit 256 µs lang genug, um die Drossel
  vollständig zu entmagnetisieren. Der Wandler arbeitet im **lückenden Betrieb
  (DCM)**; der Spitzenstrom bleibt mit 0,32 A **innerhalb** der Bauteilgrenze.
- Bei **25 kHz** beträgt die Sperrzeit nur 10 µs. Das reicht zum Entmagnetisieren
  nicht aus, der Wandler geht in den **nichtlückenden Betrieb (CCM)**, und der
  Drosselstrom schaukelt sich über etwa fünf Perioden auf, bis Transistor und
  Verluste ihn begrenzen. Belegt durch Variation der Burstlänge:

  | Perioden | 6 | 24 | 48 | 96 |
  |---|---|---|---|---|
  | Spitzenstrom | 2,09 A | 2,17 A | 2,23 A | 2,24 A |

  Das sind rund **3,6-fach über der Grenze von 600 mA** des MMBT5551.

Ursache ist nicht die Frequenz allein, sondern die Kombination aus 25 kHz und
dem fest eingestellten Tastverhältnis von 75 % (`boostDutyPercent = 75.0f`).

### Sicherheitsrelevante Folgerung

Die abweichende Frequenz auf AVR **schützt die Hardware derzeit**, statt sie zu
gefährden. Das macht den Befund nicht harmloser, sondern verlagert ihn:

1. Bei 25 kHz Dauerbetrieb überschreitet die HV-Schiene nach 40 ms mit 52,7 V
   den im `SAFETY_NOTICE` genannten Grenzwert von ±50 V.
2. **Auf ESP32 ist dieser Fall real erreichbar.** Dort setzt
   `setBoostFrequency()` die Frequenz über `ledcSetup(channel, hz, 8)`
   tatsächlich auf 25 kHz — die auf AVR wirksame unfreiwillige Begrenzung
   entfällt. Die ESP32-Variante des SDK betreibt den Wandler damit nach diesem
   Modell dauerhaft weit außerhalb der Bauteilgrenzen.
3. Ein „Beheben" der AVR-Frequenzabweichung — etwa durch Umkonfiguration des
   Timers — würde die Hardware in genau diesen Zustand versetzen. **Die
   Frequenz darf nicht korrigiert werden, ohne zugleich das Tastverhältnis zu
   begrenzen und eine Strombegrenzung vorzusehen.**

## Bezug zur Sicherheitsplanung

- Die Stromzahlen konkretisieren Befund 3 und sind vor jeder Inbetriebnahme
  durch Oszilloskop-Messung zu bestätigen (Stufe 1).
- Fall E prüft das Weglaufszenario zu Befund 6 (kein Watchdog): Hängt die
  Firmware bei aktiver Boost-PWM, läuft der Wandler unbegrenzt weiter. Bei
  25 kHz ist der ±50-V-Grenzwert nach 40 ms überschritten — das ist die
  Zeitschranke, die ein Watchdog unterschreiten muss.
- Der Widerspruch bei L1 und die fehlende Sättigungsmodellierung sind zu klären,
  bevor aus diesen Zahlen Freigabekriterien abgeleitet werden.

## Status

Modell und Schlussfolgerungen beruhen auf der Schaltplan-Annotation und
Literaturmodellen für MMBT5551 und 1N4007. **Sie ersetzen keine Messung.** Der
relative Vergleich der beiden Betriebsfälle ist gegenüber den Unsicherheiten
robust, die Absolutwerte sind es nicht.
