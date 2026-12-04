# Odoo 19 – Fit-Gap-Matrix für BANF

Stand 04.12.2026. Prüfbasis sind der technische Auftrag, der zugängliche Text der ergänzenden Analyse und die isolierten Fachproben.

| Bereich | Befund | Abnahme oder Entscheidung |
| --- | --- | --- |
| Automatische Min/Max-Beschaffung | Fit. Zwei Lagerplanerläufe hielten die RFQ bei 10 Stück. | Standard konfigurieren. |
| Manuelle Auffüllung und 0/0/1 | Teilfit. Beschaffung bestätigt. Manuelle Auffüllung speicherte in der Probe keine direkte Orderpoint-Verknüpfung. Bei 0/0/1 gab es keinen direkten Verkaufspositionsbezug. | Herkunft nur aus belegbaren Relationen ableiten. |
| Reines MTO und MTS mit Rückfall | Fit. Die geprüften Routen zeigten unterschiedliche, verfügbarkeitsabhängige Ergebnisse gemäß ihrer Beschaffungsmethode. | Route je Artikel und Lagerprozess gezielt wählen. |
| Lieferantenbündelung | Fit. Native Gruppierung und manuelle Bündelung im vorhandenen Einkaufszettel verfügbar. | Lieferanteneinstellung und Zeilenkompatibilität abnehmen. |
| OCA-BANF und Wiederholung | Teilfit. Regulärer Lagerplaner hielt 10 Stück. Direkt wiederholter Orderpoint-Aufruf erzeugte insgesamt 20 Stück. | Alternative Aufrufer, Wiederanlauf nach Commit und Parallelität prüfen. |
| Freigabe und Rollen | Weitgehend Fit. Freitextwunsch, Kostenkonto und Freigabe vorhanden. | Vertretungen, Rücknahmen und Restbedarf abnehmen. |
| Herkunft und Teilmengen | Teilfit. OCA-Zuteilungen speichern BANF-Anteile. Native Direktquellen liefern Belegbezüge mit begrenzter Mengenauflösung. | Fachlichen Bedarf einer quantitativen Einzelzuordnung bestätigen. |
| Ad-hoc-Artikel | Teilfit. Zwei unterschiedliche Freitexte blieben bei gleicher Kostenverteilung getrennt. | Kontierung, Wareneingang, QS und DATEV mit Musterbeleg abnehmen. |
| Mehrstufige Fertigung, Sperrorte und QS | Offen. Mehrstufige Probe blockiert. Sperr- und QS-Konfiguration wurde gesichtet. | Durchgängige Reservierungs-, Fertigungs- und QS-Probe nachholen. |
| Stornos und Teilwareneingang | Offen. Teilzuordnung in früherer isolierter Probe belegt. | Restmenge, Rücknahme, Storno und Neuzuordnung bis zum Wareneingang prüfen. |
| Formale T01–T24 und AUD-01–AUD-24 | Offen. Die Original-Testfallliste und der vollständige erweiterte Auditauftrag lagen nicht vor. | Die vorhandenen Fachproben bilden eine eigene Prüfreihe. |

[Standardanalyse](BANF_ODOO19_STANDARD_ANALYSE.md) · [Testergebnisse](BANF_LOKALE_TESTERGEBNISSE.md)
