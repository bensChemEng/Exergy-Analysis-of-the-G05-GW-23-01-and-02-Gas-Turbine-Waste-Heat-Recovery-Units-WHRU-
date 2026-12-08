[English](README.md) | [Deutsch](README.de.md) | [Français](README.fr.md)

# Exergieanalyse der Gasturbinen-Abhitzerückgewinnungsanlagen (WHRU) G05-GW-23-01 und 02 der Booster-Gasverdichter (Excel), Rhourde-Nouss

**Zentrale Erdgasaufbereitungsanlage Rhourde-Nouss, Südostalgerien**

<p align="center">
  <img src="Images/figure1_whru_schematic.png" alt="Schematische Darstellung der Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02" width="900">
  <br>
  <em>Abbildung 1: Abhitzerückgewinnungsanlagen G05-GW-23-01 und 02 der Booster-Gasverdichter, schematische Darstellung (nicht maßstäblich).</em>
</p>

## Inhaltsverzeichnis

- [Überblick](#überblick)
- [Methode](#methode)
- [Zentrale Ergebnisse](#zentrale-ergebnisse)
- [Warum die UA-Aufteilung wichtig ist](#warum-die-ua-aufteilung-wichtig-ist)
- [Abbildungen](#abbildungen)
- [Werkzeuge](#werkzeuge)
- [Kompetenzen](#kompetenzen)
- [Hinweise](#hinweise)

## Überblick
Exergieanalyse einer Doppelanlage von Abhitzerückgewinnungsanlagen (WHRU), die in einer zentralen Aufbereitungsanlage (Central Processing Facility, CPF) zur Erdgasbehandlung Wärme aus dem Abgas der Turbinen der Booster-Gasverdichter zurückgewinnt.

Der exergetische Wirkungsgrad einer Gasturbinen-WHRU wird aus den Exergien von Gas und Öl berechnet, die Reihe für Reihe über die 15 Reihen des Modells ausgewertet werden. Zwei Temperaturprofilkonfigurationen werden verglichen, um zu zeigen, wie die Modellannahme die Lage und die Größe der Exergievernichtung verändert.

## Methode
- Exergien von Gas und Öl, berechnet für jede der **15 Reihen** des Modells.
- Zwei Konfigurationen im Vergleich:
  - **Linearer Temperaturverlauf:** linearer Temperaturanstieg des Öls und linearer Temperaturabfall des Abgases zwischen den Ein- und Austritten der Anlage.
  - **UA-Aufteilung:** reihenspezifisches UA sowie reihenspezifische Temperaturen und Drücke.
- Exergievernichtung (ΔĖ<sub>destruction</sub>) und exergetischer Wirkungsgrad (η<sub>ex</sub>), je Reihe ausgewertet, zusammen mit dem kumulierten Anteil an der gesamten Exergievernichtung.

## Zentrale Ergebnisse
- **Exergetischer Wirkungsgrad:** η<sub>ex</sub> = **56,899 %**, bei **2,825 MW** vernichteter Exergie (für beide Konfigurationen gleich, da sie dieselben Ein- und Austrittszustände haben).
- **Verteilung der Exergievernichtung:**

| Konfiguration | Anteil der Vernichtung in den ersten 3 Reihen | Erreichter kumulierter Anteil |
|---|---|---|
| UA-Aufteilung (reihenspezifisches UA) | 50,31 % | 92,05 % bis Reihe 9 |
| Linearer Temperaturverlauf | 27,80 % | 90,38 % bis Reihe 12 |

## Warum die UA-Aufteilung wichtig ist
Ein linearer Temperaturverlauf zwischen den Ein- und Austritten beider Ströme erzwingt in jeder Reihe dieselbe Wärmeleistung (12436 kW / 15 = **829 kW**). Die Temperaturdifferenz zwischen Gas und Öl schrumpft von etwa 403 K am heißen Ende auf etwa 35 K am kalten Ende; um eine konstante Wärmeleistung zu übertragen, müsste UA daher von etwa **2,1 kW/K** in der ersten Reihe auf etwa **17,9 kW/K** in der letzten Reihe ansteigen, also um etwa den Faktor 8, während die installierten Reihen ein nahezu einheitliches UA von etwa 4 bis 6 kW/K aufweisen. Das ist physikalisch nicht möglich, weil UA durch die Geometrie und die Filmkoeffizienten jeder Reihe bestimmt wird und nicht durch das der Anlage aufgeprägte Temperaturprofil. Die UA-Aufteilung verwendet das reihenspezifische UA; dadurch fällt die Wärmeleistung je Reihe von etwa 1,7 MW in der ersten Reihe auf etwa 0,2 MW in der letzten Reihe ab, und sie zeigt, dass sich die Exergievernichtung auf die ersten Reihen der Anlage konzentriert (18,8 % in der ersten Reihe gegenüber 9,5 % beim linearen Profil), die das lineare Profil auf deutlich mehr Reihen verteilt.

## Abbildungen

<p align="center">
  <img src="Images/figure2_row_by_row_comparison.png" alt="Reihenweiser Vergleich der Profile bei linearem Temperaturverlauf und UA-Aufteilung, des exergetischen Wirkungsgrads und der Exergievernichtung" width="900">
  <br>
  <em>Abbildung 2: Reihenweiser Vergleich der Profile bei linearem Temperaturverlauf und UA-Aufteilung, des exergetischen Wirkungsgrads (η<sub>ex</sub>) und der Exergievernichtung (ΔĖ<sub>destruction</sub>).</em>
</p>

<p align="center">
  <img src="Images/figure3_combined_comparison.png" alt="Kombinierter reihenweiser Vergleich der Profile bei linearem Temperaturverlauf und UA-Aufteilung, des exergetischen Wirkungsgrads und der Exergievernichtung" width="900">
  <br>
  <em>Abbildung 3: Kombinierter reihenweiser Vergleich der Profile bei linearem Temperaturverlauf und UA-Aufteilung, des exergetischen Wirkungsgrads (η<sub>ex</sub>) und der Exergievernichtung (ΔĖ<sub>destruction</sub>).</em>
</p>

Die kombinierten OriginLab-Diagramme zeigen, wie wichtig es ist, ein reihenspezifisches UA (UA-Aufteilung) zu verwenden, anstelle eines linearen Temperaturverlaufs zwischen den Ein- und Austritten beider Ströme. Das lineare Profil erzwingt in jeder Reihe eine konstante Wärmeleistung von 829 kW, wofür UA entlang der Anlage um etwa den Faktor 8 variieren müsste; das ist für die installierte Geometrie physikalisch nicht möglich.

## Werkzeuge
Microsoft Excel: Berechnungen

Veusz: Wissenschafts Diagramme

## Kompetenzen
Exergieanalyse - Exergetischer Wirkungsgrad - Exergievernichtung - Modellierung und Analyse von Abhitzerückgewinnungsanlagen

## Hinweise

Die Eingangsdaten sind bereinigt; es sind keine vertraulichen Anlagen- oder Herstellerdaten enthalten.

*Dieses Repository ist lediglich eine Vorschau einiger Ergebnisse des in Excel entwickelten Modells (es ist keine Arbeitsmappe beigefügt).*
