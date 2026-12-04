# Odoo 19 – Implementierungsplan für BANF

Planungsstand 04.12.2026. Umsetzungsvorschlag zur Freigabe.

| Paket | Umfang | Personentage |
| --- | --- | ---: |
| Standardkonfiguration | Routen, Lieferanten-Gruppierungsregeln, Kostenkontofreigaben, Rechte und Ad-hoc-Artikel abstimmen. | 2–3 |
| Gezieltes Customizing | Abweichenden direkten Wiederaufruf eingrenzen und nur bestätigte Lücken bei Status, Herkunft oder Konvertierung schließen. | 3–6 |
| Tests und Fachabnahme | Wiederholung, Parallelität, mehrstufige Fertigung, Sperrorte/QS, Teilmengen, Storno und DATEV anhand dokumentierter Sollfälle abnehmen. | 4–6 |
| Projektdokumentation | Erweiterungspunkte, Standardaufrufe, Konfiguration, Rücknahme und Upgradeprüfung festhalten. | 1–2 |
| **Planungsrahmen** | **Eingrenzen nach formaler Abnahmeakte und Ursachenanalyse.** | **10–17** |

**Freigabepunkt.** Standardbeschaffung, OCA-BANF und vorhandenen Einkaufszettel als Zielrichtung bestätigen. Die formalen BANF-Sollfälle, die Wiederholung im alternativen Aufrufpfad und den mehrstufigen Fertigungsfall klären. Ein neues `custom_purchase_requisition`-Modul setzt eine ausdrückliche fachliche und technische Freigabe voraus.

Das Gesamtaudit AUD-01–AUD-24 ist ein separater Auftrag. Eine abschließende Go-/No-Go-Aussage für den Go-live setzt dessen vollständige Kriterien und Abnahme voraus.

[Fit-Gap-Matrix](BANF_FIT_GAP_MATRIX.md) · [Testergebnisse](BANF_LOKALE_TESTERGEBNISSE.md)
