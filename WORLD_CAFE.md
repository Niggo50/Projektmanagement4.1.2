# World Café – Stichpunkte (Milestone 2, 18.12.2026)

Alle Zahlen stammen aus `data/processed/bike_accidents_cologne.csv` und `notebooks/01_build_dataset.ipynb`.

## 1. Frage: Worum geht's?

- **Leitfrage:** Wo sollte Köln zuerst in Radinfrastruktur investieren?
- **Ansatz:** Wir schauen, wo Radfahrende verunglücken, und vergleichen das mit dem Radnetz, das die Stadt beschlossen hat.

## 2. Quellen und wie sie zusammenkommen

- **Unfallatlas 2019–2025:** alle Unfälle mit Personenschaden, die die Polizei aufgenommen hat. Daraus filtern wir Köln und Fahrradbeteiligung, das sind 12.891 Unfälle.
- **Radverkehrsnetz der Stadt Köln:** kommt nicht als Datei, sondern über eine Abfrage-Schnittstelle (WFS). Es gibt ein grünes, ein gelbes, ein straßenunabhängiges und ein geplantes Netz.
- **Verbindung:** Beide Quellen nutzen dasselbe Koordinatensystem in Metern. So messen wir für jeden Unfall den Abstand zum nächsten Netzabschnitt.

## 3. Überraschungen beim Cleaning (dein stärkster Teil)

- 2021 fehlen die führenden Nullen (`5` statt `05`). Ohne Korrektur wäre Köln 2021 einfach verschwunden, und zwar ohne jede Fehlermeldung.
- Die offiziellen Unfall-IDs von 2021 sind kaputt, weil sie gerundet wurden. Dadurch gehören 866 IDs in Deutschland zu zwei verschiedenen Unfällen. Gefunden hat das erst unser Eindeutigkeits-Check.
- Dateinamen, Spaltennamen, BOM und Dezimalkomma ändern sich je Jahrgang.
- Als Schutz bricht das Notebook bei Fehlern ab, zum Beispiel wenn 2025 nicht genau die 2.018 Unfälle hat, die wir von Hand gezählt haben.

## 4. Erste Ergebnisse und was als Nächstes kommt

- 92,8 % der Unfälle liegen höchstens 25 m vom Netz entfernt (Median 1,9 m). Das Netz ist so dicht, dass „auf dem Netz oder nicht“ kaum etwas unterscheidet.
- Am meisten Unfälle gibt es in der Innenstadt (3.267) und in Lindenthal (2.330). Anteilig am schwersten sind sie aber in Chorweiler (16,8 % schwer) und am geringsten in der Innenstadt (10,4 %). Das passt zu Forschungsfrage 2.
- Alleinunfälle ohne Auto machen 33 % aller Unfälle aus, aber 47 % der schweren Unfälle. Das passt zu Forschungsfrage 3.
- Die Unfälle nehmen zu (1.783 → 2.018), der Anteil schwerer Unfälle sinkt dagegen (15,4 % → 9,4 %). Das ist noch ungeprüft, es könnte auch an der Erfassung liegen.
- **Als Nächstes:**
  - eine selbst gesammelte Quelle per Web Scraping, zum Beispiel Radverkehrszählstellen
  - Hypothesentests im Januar
- **Größte Lücke:** Wir wissen nicht, wie viele Menschen wo Rad fahren. Rohe Unfallzahlen allein sind deshalb unfair.
