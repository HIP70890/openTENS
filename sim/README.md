# Simulation der Boost-Stufe

Netzliste: [`boost_stage.cir`](boost_stage.cir) · Ausführen mit `ngspice -b boost_stage.cir`

## Zweck

Quantifizierung der Abweichung zwischen der von der Firmware angeforderten
Boost-PWM-Frequenz (25 kHz) und der auf der Zielplattform real erzeugten
Frequenz (rund 977 Hz), **bevor** Hardware beschafft oder in Betrieb genommen
wird.

Die Firmware fordert in `boostConfig_t::boostFreqHz` 25 kHz an. Auf dem in
`platformio.ini` konfigurierten Ziel (Arduino Nano, `boostPin = 6` an Timer0)
liefert `analogWrite()` jedoch `F_CPU / (64 · 256)` = 976,6 Hz. Die Firmware
dokumentiert das per `#warning` und passt ihre interne Zeitrechnung an — der
Leistungspfad wird aber unverändert weiterbetrieben.

## Topologie

Die Schaltung wurde **nicht geschätzt, sondern aus dem Schaltplan hergeleitet**:
Die `.epro`-Datei ist ein ZIP-Container mit zeilenweisem JSON. Aus den
`COMPONENT`-, `ATTR`-, `WIRE`- und `PIN`-Records lassen sich Bauteilpositionen,
Symbol-Pinkoordinaten und Verdrahtung rekonstruieren und daraus die Netze
ableiten.

Quelle: `hardware_PCB/easyEDApro_Project/*.epro` →
`SHEET/3836d97042464e61a6fa08d117deb2a4/1.esch`

Ermittelte Netze der Boost-Stufe:

| Netz | Verbindung | Bedeutung |
|---|---|---|
| N2 | `L1.1 – Q2.C – D1.A` | Schaltknoten |
| N5 | `D1.K – C1.2 – Q3.E – Q10.E` | HV-Schiene, speist die H-Brücke |
| N1 | `R1.2 – C2.2 – Q2.B` | Basisknoten |
| N3 | `R1.1 – C2.1` | C2 liegt parallel zu R1 (Speed-up-Kondensator) |

Es handelt sich um einen klassischen BJT-Boost-Wandler. Ergänzend wurde
verifiziert, dass der TVS **D6 (SMAJ100CA) nicht auf der HV-Schiene liegt**,
sondern über den Elektrodenausgang `OUT` — er begrenzt die Zwischenkreis-
spannung also nicht.

## Bauteile

| Ref | Teil | Wert | Quelle |
|---|---|---|---|
| L1 | Sunlord SDFL1608S100KTF (LCSC C1035) | 10 µH, Bauform **0603** | Bestellnummer |
| Q2 | MMBT5551 (LCSC C511877) | NPN, 160 V, **600 mA max** | Bestellnummer |
| D1 | 1N4007 | 1000 V / 1 A **Netzgleichrichter** | Schaltplan |
| C1 | Murata GRM31CC72A475KE11L | 4,7 µF / 100 V / 1206 | Bestellnummer |
| R1 | – | 1 kΩ | Schaltplan |
| C2 | „CapAcitance" (generisch) | **kein Wert hinterlegt** | – |

## Annahmen — vor belastbaren Aussagen zu verifizieren

Die folgenden Werte sind **nicht** aus dem Schaltplan belegt:

- **`VBATT = 3,7 V`** — Der Batterietyp ist nicht spezifiziert, `BAT` ist nur ein
  zweipoliger Header. Eine einzelne LiPo-Zelle ist angenommen.
- **`CSPEED = 100 pF`** — C2 trägt im Schaltplan überhaupt keinen Wert. 100 pF ist
  ein branchenüblicher Wert für einen Speed-up-Kondensator.
- **`LDCR = 0,5 Ω`** — Gleichstromwiderstand von L1, gegen Datenblatt zu prüfen.
- **Keine Sättigungsmodellierung von L1.** Für eine 0603-Ferritdrossel mit 10 µH
  liegt der Sättigungsstrom typisch weit unter den hier simulierten Strömen. Das
  Modell ist damit **optimistisch** — real dürfte es schlechter aussehen.
- **Kein DC-Bias-Derating von C1.** X7S-MLCC verlieren unter Vorspannung stark an
  Kapazität. Auch das macht das Ergebnis optimistisch.

## Ergebnisse

Burst aus 24 Perioden (`boostUnitsPerLevel · level` = 8 · 3, `level = 3` aus dem
mitgelieferten `main.cpp`), Duty 75 %, Leerlauf.

| Kennzahl | 25 kHz (Auslegung) | 977 Hz (real auf AVR) | Grenzwert |
|---|---|---|---|
| Einschaltzeit je Periode | 30 µs | **768 µs** | – |
| Spitzenstrom durch Q2 | 0,73 A | **1,54 A** | 0,6 A (MMBT5551) |
| Spitzenverlustleistung in Q2 | 11,6 W | **29,7 W** | ca. 0,35 W (SOT-23) |
| mittlere Verlustleistung in Q2 | 0,73 W | 0,79 W | ca. 0,35 W (SOT-23) |

**Kernaussage:** Die Frequenzabweichung verdoppelt den Spitzenstrom und
verzweieinhalbfacht die Spitzenverlustleistung. Beide Betriebsfälle verletzen die
Bauteilgrenzen bereits deutlich — der reale Fall jedoch erheblich stärker. Da es
sich um einen *relativen* Vergleich derselben Schaltung handelt, ist dieses
Ergebnis gegenüber den oben genannten Unsicherheiten robust.

## Offene Frage: absolute Ausgangsspannung

Die simulierte HV-Schiene erreicht in keinem Betriebsfall die im `SAFETY_NOTICE`
genannten ±50 V:

| Fall | Ergebnis |
|---|---|
| A/B: einzelner Burst (24 Perioden) | 4,7 V bzw. 7,3 V |
| C/D: Dauerbetrieb 40 ms | 7,5 V bzw. 8,5 V |
| E: Dauerbetrieb 300 ms | 9,1 V, danach fallend |

Ein Sensitivitätstest schließt die Sperrverzögerung der 1N4007 als Ursache aus:
Mit einer schnellen Diode (`TT = 5 ns`) wird das Ergebnis nicht besser, sondern
mit 8,2 V geringfügig schlechter.

Eine Energiebilanz stützt die Größenordnung: Um 4,7 µF auf 50 V zu laden, sind
5,9 mJ nötig. Bei einem auf 0,6 A begrenzten Schaltstrom und 10 µH trägt eine
Boost-Periode höchstens 1,8 µJ bei — es wären also über 3000 Perioden nötig,
während die Firmware je Trigger nur 24 ausführt.

**Das ist noch nicht abschließend geklärt und darf nicht als Aussage über die
reale Hardware gelesen werden.** Drei Erklärungen sind möglich:

1. Eine der oben genannten Annahmen ist falsch — am ehesten `VBATT` oder der
   Induktivitätswert von L1.
2. Das Modell bildet einen relevanten Effekt nicht ab.
3. Die Baugruppe erzeugt tatsächlich deutlich weniger als 50 V. Dafür spricht,
   dass das `SAFETY_NOTICE` die ±50 V als *empfohlene Obergrenze* nennt und nicht
   als Ausgangswert des Geräts.

Zu klären durch Messung am Aufbau. Bis dahin ist die absolute Spannungsangabe
dieser Simulation **nicht** zu verwenden.

## Bezug zur Sicherheitsplanung

- Die Strom- und Verlustleistungszahlen konkretisieren Befund 3 und sind vor
  jeder Inbetriebnahme durch Oszilloskop-Messung zu bestätigen (Stufe 1).
- Fall E prüft das Weglaufszenario: Wenn die Firmware hängt, während die
  Boost-PWM aktiv ist, läuft der Wandler unbegrenzt weiter. Die Zeit bis zum
  Erreichen einer gefährlichen Spannung ist die Reaktionszeit, die ein Watchdog
  unterschreiten muss (Befund 6). Nach aktuellem Modellstand tritt der kritische
  Fall nicht ein — diese Aussage steht und fällt jedoch mit der oben offenen
  Frage zur Absolutspannung.
