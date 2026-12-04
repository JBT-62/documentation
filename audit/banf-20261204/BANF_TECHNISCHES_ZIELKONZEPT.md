# Odoo 19 – Technisches Zielkonzept für BANF

Vorschlag zur Fachfreigabe, 04.12.2026.

- **Bedarf und Freigabe.** Odoo-Routen steuern die automatische Beschaffung. Für jeden Prozess festlegen, ob der Bedarf direkt in eine RFQ oder in OCA-BANF läuft. Abteilungen erfassen Bestellwünsche, berechtigte Genehmiger entscheiden und Einkauf bündelt die freigegebenen Positionen. Bestehenden Einkaufszettel und OCA-Zustandsmaschine weiterverwenden.
- **Status und Restmenge.** Den gewünschten RFQ-Status aus gültigen Zuteilungen ableiten. Genehmigte Menge, Einkaufszuteilung, offene Menge und Wareneingang getrennt darstellen. Bei Rücknahme und Storno die Zuordnung nachvollziehbar korrigieren.
- **Herkunft.** Beleg-, Bewegungs-, Meldebestands- und OCA-Relationen zuerst nutzen. Bei Bestandsunterdeckung die Meldebestandsregel als Ursprung darstellen und beteiligte Aufträge nur aus belastbaren Informationen ableiten. Fachlichen Anforderer, Genehmiger, Einkäufer und technischen Ersteller getrennt führen.
- **Mengen pro Quelle.** `x_demand_source` als Such- und Anzeigemerkmal erwägen. `purchase.demand.origin` erst bei bestätigtem Bedarf an einer quantitativen Nachweiskette für Direktkäufe ergänzen. OCA-Zuteilungen referenzieren und freigegebene Mengenänderungen revisionsfähig erfassen.
- **Bündelung.** Lieferantenbezogene Standardgruppierung und vorhandene Sammelaktionen verwenden. Lieferant, Firma, Währung, Vorgangsart, Einheit, Termine, Beschreibung und Kontierung bei der Zeilenkompatibilität berücksichtigen. Unterschiedliche Ad-hoc-Beschreibungen bleiben auf separaten Einkaufszeilen.
- **Freitext und Folgeprozesse.** Den generischen Artikel ohne Bestandsführung erst bei der RFQ-Umwandlung zuweisen. Identität und Mengeneinheit des vorhandenen Ad-hoc-Artikels abstimmen. Wareneingang, QS, Aufwand, Steuern, Rechnungsprüfung und DATEV anhand eines vollständigen Musterbelegs abnehmen.

[Standardanalyse](BANF_ODOO19_STANDARD_ANALYSE.md) · [Implementierungsplan](BANF_IMPLEMENTIERUNGSPLAN.md)
