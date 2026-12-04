# Odoo 19 – Lokale Testergebnisse für BANF

Stand 04.12.2026. **15 bestanden, eine Abweichung und ein blockierter Fall.** Die Fachproben liefen in einem temporären isolierten Restore. Die Prüfdaten wurden zurückgerollt. Produktionsdaten wurden während der Prüfung nicht beschrieben.

| Fall | Ergebnis |
| --- | --- |
| A00 | PASS. Lager-, Beschaffungs- und QS-Modellbestand bestätigt. |
| A01 | PASS. MTO, Bestand 10, Verkauf 3, RFQ 3. |
| A02 | PASS. MTO, Bestand 0, Verkauf 3, RFQ 3. |
| A03 | PASS. MTS, Bestand 10, Verkauf 3, Menge 3 zugewiesen, keine RFQ. |
| A04 | PASS. Automatisch Min/Max 5/10 bei Bestand 0. RFQ 10 nach wiederholtem Regelaufruf. |
| A05 | PASS. Manuelle Auffüllung mit RFQ 10 und Herkunftstext zur Meldebestandsregel. Keine direkte Orderpoint-Verknüpfung an der Einkaufszeile. |
| A06 | PASS. 0/0/1 deckt Fehlmenge 3. Orderpoint-Bezug ohne direkten Verkaufspositionsbezug. |
| A07 | FAIL. Beim direkten Wiederaufruf blieb OCA-BANF-Menge bei unverändertem Bedarf nicht stabil. 10 Stück im ersten Lauf, 20 im zweiten Lauf. |
| A08 | BLOCKED. Mehrstufiger Fertigungsfall im Restore durch Zielbeschränkung der Etikettenintegration blockiert. |
| A09 | PASS. Standardgruppierung erzeugt zwei Anfragen über 2 und 5 mit eigenen Auftragsbezügen. |
| A10 | PASS. Abteilungswunsch ohne Artikel in Freigabe, ohne RFQ. |
| A11 | PASS. Tagesgruppierung bündelt 2 und 5 zu einer Zeile über 7. Beide Auftragsbezüge bleiben erhalten. |
| A12 | PASS. MTS mit Rückfall, Bedarf 3 und Bestand 10. Keine RFQ. |
| A13 | PASS. MTS mit Rückfall, Bedarf 3 und Bestand 1. RFQ über Fehlmenge 2. |
| A14 | PASS. Eine RFQ, zwei Zeilen für verschiedene Freitexte mit Mengen 2 und 5 und eigener Zuteilung. |
| A15 | PASS. Zwei reguläre Lagerplanerläufe bei Min/Max 5/10. Eine RFQ über 10. |
| A16 | PASS. Zwei reguläre Lagerplanerläufe bei Min/Max 5/10 mit OCA. Eine BANF-Zeile über 10 im Entwurf. |

A07 und A16 betreffen unterschiedliche Aufrufpfade. Die Probe mit dem regulären Lagerplaner bestätigt keine Wiederanläufe über getrennte Transaktionen. Frühere isolierte Einkaufszettelproben bestätigten unter anderem Teilzuordnungen mit Restmenge sowie den Erhalt bereits zugeteilter Mengen beim Bündeln.

## Quellenstatus T01–T24 und AUD-01–AUD-24

Die sichtbaren Branch-Stände von `JBT-62/documentation` wurden abgeglichen. 12.797 von 12.865 Branch-Spitzen hatten identische Commit-IDs mit sichtbaren offiziellen Odoo-Branch-Spitzen. Für die übrigen 68 Branches wurden die 63 unterschiedlichen Dateibäume und 4.373 Textdateiversionen durchsucht. Die ursprüngliche BANF-Spezifikation und der Originalwortlaut von T01–T24 blieben offen. Historische Zwischenstände waren außerhalb dieser Suche. Der erweiterte AUD-Prüfauftrag liegt als separate Ankündigung vor. Seine konkreten Abnahmekriterien wurden noch nicht geprüft.

[GitHub-Branches](https://github.com/JBT-62/documentation/branches) · [Offizielles Odoo-Repository](https://github.com/odoo/documentation) · [Implementierungsplan](BANF_IMPLEMENTIERUNGSPLAN.md)
