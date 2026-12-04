# 3D-Modellierungsaufträge für ALF

[English](3D-MODELING-EN.md) · [Anleitung zu Arbeitsumgebung und Abgabe](README.md)

## Mit den Unity-Szenen arbeiten

Öffnet Use-Cases in Unity. Sucht im Projektfenster nach den unten genannten Szenen und Prefabs. Findet die genannten Objekte in der Hierarchie und probiert die Lektion im Play-Modus aus. Leitet aus der vorhandenen Platzierung, Größe, Bewegung sowie aus Griffpunkten und Bedienelementen ab, was das Modell leisten muss. Offene Gestaltungsdetails könnt ihr passend zur Szene selbst entscheiden und kurz festhalten. Fragt nach, wenn sich eine Anforderung, die für die Lektion oder die Passform wichtig ist, aus der Szene nicht ableiten lässt.

Erstellt eigene Meshes, Texturen und Beschriftungen für die Lehrszenarien in diesem Auftrag. Im Projekt erstellte Modelle mit KI-Unterstützung sind in Ordnung. Nutzt die vorhandenen Assets als Referenz für Position, Funktion und Maße. Baut den Ersatz von Grund auf neu. Heruntergeladene Meshes, Hersteller-CAD, Texturen und Grafiken gehören weder in die Abgabe noch ins öffentliche HIWI-Repository. Ein Import oder ein funktionierendes Prefab allein belegt die Herkunft seiner Bestandteile nicht.

## Priorität 1 · Genutzte Importmodelle ersetzen

Beginnt parallel mit dem **Vakuumgreifer im fischertechnik-Stil** und dem **Roboterarm in UPS**. Bearbeitet danach den Kran aus OOP und die Elektronik-Assets.

| Modell | Szene oder Prefab und Anforderungen |
| --- | --- |
| **Modulare Vakuumgreifer-Anlage** | Beginnt in der Szene Kinematic Building Blocks oder beim Prefab VakuumGreifer. Das AR-Pre-Training zeigt, wie die Anlage wiederverwendet wird. Sucht `VakuumGreifer` und probiert die Bedienelemente aus, um Verfahr-, Dreh- und Greifbewegungen zu erkennen. Baut die Anlage aus eigenen, vereinfachten Bauteilen nach. Haltet den festen Rahmen und die unabhängig beweglichen Baugruppen getrennt. Übernehmt die vorhandenen Bewegungsachsen, Freiräume, den Kontaktpunkt des Greifers und die im Pre-Training genutzten Schnittstellen. Beginnt mit einer Anlage und verwendet wiederkehrende Bauteile mehrfach. |
| **Dobot-Roboterarm** | UPS, Dobot_Adjusted-Prefab. Sucht `Dobot Assembly`. Testet die Explosionsansicht, greift die Einzelteile und setzt sie mit Return Parts zurück. Erstellt einen markenfreien Arm mit gut unterscheidbaren Teilen, die den vorhandenen beweglichen und greifbaren Teilen entsprechen. Behaltet deren Einbaupositionen, Drehpunkte und Griffbereiche bei. |
| **Funduino-Platine und Lehrwürfel** | AR Circuit verwendet `Funduino_CUBE_v2.fbx` und eine Grafik zur Pinbelegung. In OOP werden das Funduino_CUBE_v1-Prefab und das Funduino-Prefab verwendet. Ermittelt in den Szenen die relevanten Anschlusspositionen, die Ausrichtung und die AR-Registrierung. Vergleicht v1 und v2, bevor ihr Geometrie wiederverwendet. Erstellt für die AR-Lektion eine eigene Grafik auf Grundlage der geprüften Pinbelegung. |
| **Modularer Kran** | Sucht `kran_test.fbx` in OOP. Erstellt ein eigenes Ersatzmodell und behaltet die in der Lektion genutzten Bewegungen und Anschlusspunkte bei. Verwendet Bauteile der Vakuumgreifer-Anlage erneut, wo sie passen. Trennt feste und bewegliche Baugruppen, damit der Kran auch in künftigen Lektionen einsetzbar ist. |

## Weitere Importe prüfen

- **LED für die Explosionsansicht.** Sucht in Unity nach `LED explode` oder `LED Explosion`. Falls die Demo bestehen bleibt, erstellt eine zerlegbare LED mit den dafür benötigten Innenteilen. Für eine gewöhnliche LED dienen die projekteigenen Elektronikmodelle aus der MR Workbench als Ausgangspunkt.
Unity-Paketbeispiele und Vorlagen-Assets liegen außerhalb dieses Modellierungsauftrags. Das ALF-Team klärt, welche Dateien bei einer späteren Veröffentlichung mitgeliefert und welche über Unity installiert werden.

## Priorität 2 · Platzhaltermodelle verbessern

| Szenario | Modelle |
| --- | --- |
| Audio Wave Lab | Ein wiederverwendbarer Lautsprecher für beide Schallquellen mit sichtbarer Membran und mittigem Quellanker an der Vorderseite. Ein generisches Einsatzfahrzeug mit separater Warnleuchte auf dem Dach und Ausrichtung entlang der vorhandenen Fahrtrichtung. |
| Radar Wave Lab | Ein fester Standfuß mit einem separaten, drehbaren Antennenkopf für die virtuelle Lektion sowie ein gut erkennbarer Quadrocopter mit separatem sichtbarem Reflektor. Übernehmt den vorhandenen Drehpunkt und den nach vorne gerichteten Anker. Lasst Platz für den Richtungspfeil der Lektion. |
| Radar-Lab-Console-Prefab und Electric Field Lab | Optionale Überarbeitung der Gehäuse der Radarkonsole und der E-Feld-Sonde. Erhaltet den Platz für Anzeige und Bedienelemente sowie Griffbereich, Messspitze und Beschriftungsposition der Sonde. |
