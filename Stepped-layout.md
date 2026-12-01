

## Turn ON/OFF stepped layout

Under "Row Expansion" in the formatting pane, there is an option called "Stepped Layout":

![image](https://github.com/user-attachments/assets/12b60062-81e2-42d4-9795-d0965f5b3fc9)

When ON, children in the row hierarchy will be expanded in a separate column, instead of being showed below the parent.

![image](https://github.com/user-attachments/assets/859c8f70-d03a-4947-a918-0450fd048945)

![image](https://github.com/user-attachments/assets/eb17af53-8fac-441e-949a-c28fffe0080a)

## Parent labels
Turn OFF the "Show parent label" to avoid parent name shown on all rows. Here "Sales" is only visible on the parent row:
![image](https://github.com/user-attachments/assets/84c41e7c-d02c-47d0-8e0a-65327bf408b3)

## Show leaf level only
_Available from version 9.2.0.0_

With Stepped layout, every parent row normally has its own line above its children. Turn ON "Show leaf level only" to show only the lowest level of the row hierarchy. The parent label moves onto the line of its first child, in its own stepped column, and the row subtotals stay visible under each group. This is useful for compact reports that list the detail lines under their totals.

To turn it on:

1. Select the visual and open **Row expansion** in the **Format pane**.
2. Turn ON **Stepped Layout**.
3. Turn ON **Show leaf level only**.

Things to note:

* **Show leaf level only** only has an effect when **Stepped Layout** is ON.
* **Row subtotals are always on** while Show leaf level only is ON, so every open group gets its subtotal line. The **Row subtotals** group in the **Totals** card shows the message _"Row subtotals is always on while Show leaf level only is on."_ and the **Per row level** option is hidden. If Per row level was on but Row subtotals was off, Per row level is turned off. To get it back, switch Show leaf level only OFF, turn Row subtotals ON, then switch Show leaf level only back ON.
* A collapsed parent keeps its own line, since it has no visible children to move onto.
* It also works with **Upwards expansion**.
* The **Export to Excel** file uses the same layout as the visual.

## Stepped layout and ragged hierarchies
_Fixed in version 9.2.0.0_

Stepped layout can be combined with the [Ragged hierarchies](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Ragged-hierarchies) options. Earlier versions could show duplicated rows or miss hierarchy levels with this combination, and the Excel export showed all rows collapsed.