# Odoo 19 – Standardanalyse für BANF und Beschaffung

Prüfstand 04.12.2026. Die Analyse basiert auf Odoo Enterprise 19.0+e.20261124, dem installierten OCA-Modul `purchase_request` 19.0.1.0.4 und dem vorhandenen Einkaufszettel. Separate Commit-IDs der installierten Community- und Enterprise-Quellen waren im Paket nicht hinterlegt. Die lokalen Paket- und Dateinachweise liegen in der Projektakte.

## Beschaffungsauslöser

| Fall | Quellcode und lokaler Nachweis |
| --- | --- |
| Automatisches Min/Max | `stock.warehouse.orderpoint._procure_orderpoint_confirm` löst die Beschaffung aus. Bei Bestand 0 und Min/Max 5/10 wurde eine Angebotsanfrage (RFQ) über 10 Stück erzeugt. |
| Manuelles Auffüllen | `stock.warehouse.orderpoint.action_replenish` erzeugte eine RFQ über 10 Stück. In der Probe war die Meldebestandsregel im Herkunftstext sichtbar, die RFQ-Zeile hatte keine direkte Verknüpfung zur Regel. |
| 0/0/1 | Die Prognoseunterdeckung führte zu einer RFQ über 3 Stück mit Bezug zur Meldebestandsregel. Eine direkte Verkaufspositionszuordnung lag nicht vor. |
| Reines MTO | Die generierte Lagerroute verwendet `make_to_order`. Ein Verkauf über 3 Stück erzeugte jeweils eine RFQ über 3 Stück bei Bestand 0 und bei Bestand 10. |
| MTS | Bei Bestand 10 und Verkaufsbedarf 3 wurden 3 Stück zugewiesen. Es wurde keine RFQ erzeugt. |
| MTS mit Rückfall auf MTO | Die temporär konfigurierte Regel `mts_else_mto` erzeugte bei Bedarf 3 und Bestand 10 keine RFQ, bei Bestand 1 dagegen eine RFQ über 2 Stück. Im zweiten Fall war der Verkaufsauftrag im Herkunftstext sichtbar. Ein direkter Verkaufspositionsbezug über RFQ-Zielbewegungen fehlte. |
| Mehrstufige Fertigung | Standard `_run_manufacture` und die vorhandene lokale Erweiterung wurden im Quellcode abgeglichen. Der isolierte Ende-zu-Ende-Fall war durch eine Zielbeschränkung der Etikettenintegration blockiert. |
| Abteilungswunsch | Der vorhandene Bestellwunsch akzeptiert Freitext, Begründung, Kostenkonto und optional einen Artikel. Die Probe ohne Artikel landete in der Freigabe und erzeugte keine RFQ. |

[Odoo-Dokumentation zu MTO](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/mto.html) · [Odoo-Dokumentation zu Meldebeständen](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/reordering_rules.html) · [MTO-Dokumentation im Fork](https://github.com/JBT-62/documentation/blob/19.0/content/applications/inventory_and_mrp/inventory/warehouses_storage/replenishment/mto.rst)

## RFQ und Herkunft

- `purchase_stock/models/stock_rule.py` enthält `_run_buy`, `_make_po_get_domain`, `_prepare_purchase_order`, `_get_procurements_to_merge`, `_merge_procurements` und `_update_purchase_order_line`. Die Kopfgruppierung berücksichtigt unter anderem Lieferant, Firma, Vorgangsart, Einkäufer, Währung und Entwurf. Nach Lieferanteneinstellung kommen Referenzen und Tages- oder Wochenintervalle hinzu.
- `purchase_stock/models/purchase_order_line.py` enthält `_find_candidate` und `_prepare_purchase_order_line_from_procurement`. Der Code sucht kompatible Einkaufszeilen und übernimmt insbesondere Mengen, Termine und Zielbewegungen.
- Mit Standardgruppierung entstanden für zwei auftragsbezogene Bedarfe über 2 und 5 Stück zwei Entwürfe. Mit Tagesgruppierung entstanden eine RFQ und eine Zeile über 7 Stück. Beide Verkaufsbezüge blieben über Zielbewegungen nachvollziehbar.
- `origin` ist Anzeigetext. `stock.reference`, Zielbewegungen und Orderpoint-Felder tragen Belegbezüge. Native Verknüpfungen speichern keine vollständige Teilmengenzuordnung pro Direktquelle. OCA führt für BANF-Anteile ein eigenes Zuteilungsmodell.
- `purchase.requisition` dient Lieferantenvereinbarungen. Enterprise Approvals lag als Code vor und war in der geprüften Umgebung nicht aktiv. Für interne Anträge ist die installierte OCA-BANF mit vorhandenem Einkaufszettel die Grundlage.

[Standardcode Lagerregel](https://github.com/odoo/odoo/blob/19.0/addons/stock/models/stock_rule.py) · [Standardcode Einkaufsregel](https://github.com/odoo/odoo/blob/19.0/addons/purchase_stock/models/stock_rule.py) · [Standardcode Einkaufsposition](https://github.com/odoo/odoo/blob/19.0/addons/purchase_stock/models/purchase_order_line.py) · [OCA Purchase Request](https://github.com/OCA/purchase-workflow/tree/19.0/purchase_request)

[Fit-Gap-Matrix](BANF_FIT_GAP_MATRIX.md) · [Lokale Testergebnisse](BANF_LOKALE_TESTERGEBNISSE.md)
