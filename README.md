# XYZ für OP-1 Field

XYZ v14 ist ein Pattern-Sequencer für das OP-1 Field. Acht Spuren teilen sich acht Szenen. Jede Spur hat acht Patterns mit jeweils eigener Länge und Teilung und bis zu 64 Steps. Der Sound gilt für die gesamte Spur. Dieses Manual verwendet die englischen Bezeichnungen des Displays. Die Bilder zeigen XYZ im OP-1-Field-Emulator.

![XYZ Steps mit 16 Steps und den vier Hauptseiten](images/steps.png)

## Installieren über Open Field

Voraussetzung ist ein OP-1 Field mit OS **1.7.3** und installiertem **Open Field**. XYZ v14 wurde mit **Open Field 0.31 / Base 49** im Emulator geprüft. Für die erste Open-Field-Installation folge der Anleitung des Projekts. [Open-Field-Anleitung](https://github.com/LaP0573/open-field/blob/main/docs/guide.md)

1. Lade [XYZ.pack](https://github.com/ha1dcre/xyz-field/releases/latest/download/XYZ.pack) aus dem Release herunter.
2. Starte das OP-1 Field normal und verbinde es per USB-Datenkabel mit dem Computer.
3. Öffne den [Open-Field-Installer](https://lap0573.github.io/open-field/) in Chrome und wähle **Connect**. Füge im Pack-Bereich über **+** die Datei `XYZ.pack` hinzu.
4. Sende die Änderungen und bestätige am OP-1 Field mit **T1**. Warte den Neustart ab.
5. Drücke **Synth** oder **Drum**. Halte **Shift** und drücke **Sequencer**. Wähle **XYZ** mit Blau und bestätige mit **Sequencer**. Die Auswahl wird für Synth und Drum getrennt gespeichert.

Bei einem Update mit demselben Namen ersetzt der Installer die bisherige `XYZ.pack`. Falls noch `patterntracks.pack` installiert ist, markiere diesen alten Eintrag einmal im selben Vorgang zum Entfernen.

## Das erste Pattern

1. Öffne **T1 Steps** und wähle die Spur mit den Sound-Slot-Tasten **1–8**.
2. Spiele eine Note oder einen Akkord auf dem Keyboard. Du hörst die Eingabe direkt. Beim Loslassen der letzten Taste speichert XYZ den Step und geht weiter. **Shift + Keyboard** fügt Töne zum aktuellen Step hinzu.
3. Gehe mit **← / →** zurück oder weiter. Mit **Shift + obere Tastenreihe** kannst du in der aktuellen Bank direkt springen. **Synth–Mixer** sind Steps 1–4, **T1–T4** sind 5–8, die **Sound-Slots 1–8** sind 9–16.
4. Drehe **Orange**, um einen Akkord über mehrere Steps zu halten. Klicke **Orange**, um den Step vorzuhören. **Blau klicken** schaltet zur nächsten 16er-Bank.
5. Drücke **PLAY**. Ein kurzer Druck auf die **Schere** leert den gewählten Step. Halten und Loslassen leert das Pattern. **Drop** holt das letzte Löschen im selben Pattern zurück.

## Sounds, Samples und Skalen

![Sound-Seite mit direktem Zugriff auf den Synth- und Drum-Browser](images/sound.png)

Öffne **T2 Sound** und wähle die Spur. **Blau klicken** öffnet den Synth-Browser, **Orange klicken** den Drum-Browser. Beide enthalten ihre Sampler-Presets. In der Field-Liste wählst du mit Blau die Kategorie und mit Ocker das Preset. Spiel zum Vorhören auf dem Keyboard und drücke **Sequencer**, um den Sound für diese XYZ-Spur zu übernehmen.

XYZ übernimmt Sampler-Presets einschließlich der Pad-Einstellungen unterstützter Drum-Kits. Native Engines werden als kurze Stereoaufnahmen übernommen. Längere Klangverläufe können sich daher anders anhören als im Original-Patch.

- **Shift halten** zeigt unter **Sound** die Einstellungen für Tonart, Skala und Tastaturmodus. **Blau** wählt die Tonart, **Ocker** die Skala und **Grau** zwischen `NOTE`, `TRIAD` und `SEVENTH`.
- **Grau klicken** öffnet die Details mit den eingebauten Sounds und den WAV-Slots. Eigene One-Shots liegen im Ordner **XYZ Samples** als `sample1.wav` bis `sample8.wav`. Verwende PCM-WAV, 44,1 kHz, 16 Bit, bis zu zwei Sekunden. Für WAV-Slots stellen Ocker, Grau und Orange Attack, Decay und Release ein.

## Step Locks, Commands und Live Fill

![XYZ Step Commands mit Reverse und der direkten Step-Auswahl](images/commands.png)

Halte **Shift + eine Step-Taste der oberen Reihe**, um **Step Locks** zu öffnen. Ein Klick auf **Blau** öffnet **Step Automation** mit Sample-Start, Pitch, Lowpass und FX Wet. **Shift** zeigt Timing und Bedingungen. Halte **Shift + Step** und drücke **← / →**, um den Anschlag vor- oder zurückzuschieben.

- **Shift + Orange-Klick** öffnet **Step Commands**. Obere Tastenreihe und Pfeile wählen den Step im Menü. **Blau drehen** wählt den Command, **Ocker** stellt seine Chance ein. **Grau klicken** löscht den Command. **Shift + Blau-Klick** wechselt die Bank, **Blau-Klick** geht zurück.
- **Reverse** kehrt bei jeder Auslösung die Laufrichtung um. **Forward** setzt sie auf vorwärts. **Stutter** wiederholt den Anschlag. **Shift + Schere** hält den gewählten Live-Punch.
- **Shift + PLAY** aktiviert Fill, solange **PLAY** gehalten wird. Bei vorgezogenen Steps gilt die Fill-Entscheidung zum vorgezogenen Zeitpunkt gemeinsam für Note, Command und FX Wet.

## Szenen und Projekte

![Pattern View mit acht Spuren und ihren individuellen Längen](images/pattern-view.png)

Öffne **T3 Scenes**. Die ersten acht chromatischen Klaviertasten starten Szene 1–8. Während der Wiedergabe wechselt die Szene an der nächsten Taktgrenze. **Shift + Klaviertaste** wählt eine Szene zum Editieren. Ein zweiter Druck auf **T3** öffnet die **Pattern View**. **Blau** blättert, **1–8** wählt eine Spur und **Orange klicken** öffnet deren Steps.

In **Scenes** wählt **Blau** das Pattern der Spur, **Grau drehen** die Folgeszene und **Orange drehen** die Anzahl der Takte bis zum Wechsel. **Grau klicken** aktiviert eigene Mutes und FX-Wet-Werte für die Szene. Kopiere eine Szene mit **Shift + Lift**, wähle das Ziel und drücke **Shift + Drop**. XYZ legt dabei unabhängige Patterns an, wenn passende Slots frei sind.

Jedes Tape hat seine XYZ-Bank. XYZ speichert nach einer kurzen Pause, **Shift + REC** speichert sofort. Mit **Shift + Ocker-Klick** in **Scenes** setzt du einen temporären Speicherpunkt. **Shift + Orange-Klick** stellt ihn wieder her. In diesem Modus übernimmt **Shift + REC** die Änderungen dauerhaft.

## Mix, Effekte und Aufnehmen

![Tape Route mit Zielspur, Take-Länge, Tape-Tempo und Cue](images/tape-route.png)

In **T4 Mix** stellt Blau den Spurpegel und Ocker das Panorama ein. **Shift + 1–8** schaltet Spuren stumm. **Orange klicken** öffnet **Track FX**. Dort wählst du den Effekt mit Blau und den Wet-Anteil mit Ocker. **Grau klicken** öffnet **Tape Route**.

1. Wähle in **Tape Route** die XYZ-Spur und stelle mit **Blau** das Tape-Ziel ein. Mehrere XYZ-Spuren können auf dasselbe Ziel gehen.
2. Wähle mit **Ocker** `FREE` oder 1, 2, 4 bzw. 8 Takte. **Ocker klicken** speichert bei stehendem Tape die Position als Cue, **Orange klicken** ruft sie zurück.
3. Wechsle zu **Tape** und wähle das Ziel. Mit dem Open-Field-Pack **8 tracks** erreichst du die Ziele 5–8 über **Tape halten + T1–T4**. Wähle die interne Klangquelle zum Aufnehmen.
4. Halte **REC** und drücke **PLAY**. Ein fester Take beginnt ab Step 1 und folgt dem Tape-Tempo. Jeder Durchlauf schreibt auf die gewählte Tape-Spur.

## Hilfe und Fehlerbehebung

![XYZ Help mit vier Karten zur Step-Eingabe](images/help.png)

**Help** öffnet die Hilfe zum aktuellen Tab. **T1–T4** springen zum Thema, **Blau** oder **← / →** blättern. **Help** schließt die Ansicht wieder.

- **Kein Sound** – Prüfe die Spur im Mixer und spiele sie unter **Sound** vor. Meldet XYZ `DSP OFF`, prüfe den Pack-Start und die Open-Field-Base.
- **Ein Effekt wird trocken** – `FX DRY` markiert Spuren, deren Effekt XYZ unter hoher Last vorübergehend trocken schaltet. Die Anzeige im Mixer zeigt DSP-Last und Stimmenzahl.
- **Projekt sichern** – Sichere das Tape und die zugehörigen XYZ-Daten unter `user/pf/patterntracks/`. Bei eigenen WAVs gehört auch **XYZ Samples** zur Sicherung.
- **Pack entfernen** – Im Open-Field-Installer neben XYZ **Remove** wählen und die Änderung am Gerät bestätigen. Die Datenordner bleiben erhalten.

Die v14-Bedienung wurde im Emulator geprüft.

## Download und Rechte

Dieses Repo enthält die Anleitung und die Dateien für den öffentlichen Download des Packs. Der XYZ-Quellcode ist privat. Open Field ist die separat installierte Laufzeit des Packs. [Open Field und seine Lizenz](https://github.com/LaP0573/open-field)
