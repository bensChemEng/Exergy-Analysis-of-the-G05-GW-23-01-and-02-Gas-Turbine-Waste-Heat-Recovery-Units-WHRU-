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
- [Werkzeuge](#werkzeuge)
- [Kompetenzen](#kompetenzen)
- [Hinweise](#hinweise)

## Überblick
Exergieanalyse einer Doppelanlage von Abhitzerückgewinnungsanlagen (WHRU), die in einer zentralen Aufbereitungsanlage (Central Processing Facility, CPF) zur Erdgasbehandlung Wärme aus dem Abgas der Turbinen der Booster-Gasverdichter zurückgewinnt.

Der exergetische Gesamtwirkungsgrad einer Gasturbinen-WHRU wird aus den Exergien von Gas und Öl berechnet, die Reihe für Reihe über die 16 Reihen der Anlage ausgewertet werden. Zwei Temperaturprofilkonfigurationen werden verglichen, um zu zeigen, wie die Modellannahme die Lage und die Größe der Exergievernichtung verändert.

## Methode
- Exergien von Gas und Öl, berechnet für jede der **16 Reihen** der WHRU.
- Zwei Konfigurationen im Vergleich:
  - **Linearer Temperaturverlauf:** linearer Temperaturanstieg des Öls und linearer Temperaturabfall des Abgases zwischen den Ein- und Austritten der Anlage.
  - **UA-Aufteilung:** reihenspezifisches UA sowie reihenspezifische Temperaturen und Drücke.
- Exergievernichtung (ΔĖ<sub>destruction</sub>) und exergetischer Wirkungsgrad (η<sub>ex</sub>), je Reihe ausgewertet, zusammen mit dem kumulierten Anteil an der gesamten Exergievernichtung.

## Zentrale Ergebnisse
- **Exergetischer Gesamtwirkungsgrad:** η<sub>ex</sub> = **56,90 %**, bei **2,825 MW** vernichteter Exergie.
- **Verteilung der Exergievernichtung:**

| Konfiguration | Anteil der Vernichtung in den ersten 3 Reihen | Erreichter kumulierter Anteil |
|---|---|---|
| UA-Aufteilung (reihenspezifisches UA) | 50,31 % | 92,05 % bis Reihe 9 |
| Linearer Temperaturverlauf | 27,80 % | 90,38 % bis Reihe 12 |

## Warum die UA-Aufteilung wichtig ist
Ein linearer Temperaturverlauf zwischen den Ein- und Austritten beider Ströme erzwingt in jeder Reihe ein konstantes UA von **850 kW/°C**. Das ist physikalisch nicht möglich, weil sich UA von Reihe zu Reihe ändert, wenn Wärme zwischen dem Abgas und dem in den Rohren strömenden Wärmeträgeröl übertragen wird. Die abklingende UA-Aufteilung erfasst diese Änderung und zeigt, dass sich die Exergievernichtung auf die ersten Reihen der Anlage konzentriert, die das lineare Profil auf deutlich mehr Reihen verteilt.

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

Die kombinierten OriginLab-Diagramme zeigen, wie wichtig es ist, über jede Reihe eine abklingende UA-Aufteilung zu verwenden, anstelle eines linearen Temperaturverlaufs zwischen den Ein- und Austritten beider Ströme, der in jeder Reihe ein UA von 850 kW/°C erzwingt. Das ist physikalisch nicht möglich, da sich UA in jeder Reihe ändert, wenn Wärme zwischen dem Abgas und dem Wärmeträgeröl in den Rohren übertragen wird.

## Werkzeuge
Microsoft Excel (Berechnungen), Veusz (Diagramme)

## Kompetenzen
Exergieanalyse - Exergetischer Wirkungsgrad - Exergievernichtung - Modellierung und Analyse von Abhitzerückgewinnungsanlagen

## Hinweise

Die Eingangsdaten sind bereinigt; es sind keine vertraulichen Anlagen- oder Herstellerdaten enthalten.

*Dieses Repository ist lediglich eine Vorschau einiger Ergebnisse des in Excel entwickelten Modells (es ist keine Arbeitsmappe beigefügt).*
