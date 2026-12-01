Financial Reporting Matrix includes a set of buttons that report consumers can interact with directly. Each button is enabled and configured individually in the **Format pane**, and all buttons share a common styling system.

| Button | Description |
|---|---|
| [**Commenting**](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Commenting) | Add and view text comments attached to rows or cells |
| [**Export to Excel**](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Export-to-Excel) | Download the matrix data as an Excel file with all formatting applied |
| [**Search** (*from v9.1*)](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Search-button) | Search for rows by keyword across all hierarchy levels |
| [**Sorting**](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Sorting-rows-columns) | Sort rows or columns directly from the visual |


---

## Group button
_Available from version 9.1.x.x_

When **Group button** is enabled, all toolbar buttons are collected into a single grouped control. The icon position, size, and style set under **Group button** apply to all buttons in the group.

![Group button settings in the format pane](https://github.com/user-attachments/assets/b3d710ab-b6bc-436e-b589-35eaeb02df1a)

| Setting | Description |
|---|---|
| **Icon position** | Where the group button appears on the visual (e.g. Bottom-right) |
| **Automatic hide icon** | Hides the button until the user hovers over the visual |
| **Transparent background** | Removes the button background fill |
| **Border** | Adds a border around the button |
| **Button size** | Controls the size of the button (Small / Medium / Large) |

The grouped buttons appear as a single **...** icon on the visual:

![Group button collapsed](https://github.com/user-attachments/assets/ec9f81c5-fd3b-40c7-8c46-4d19622f7853)

Clicking the **...** expands the group to show all enabled buttons:

![Group button expanded](https://github.com/user-attachments/assets/83158639-782b-40c0-862e-1bf3b96328ac)

To collapse the buttons again, click **X**.

---

## Show format pane options
_Available from version 9.2.0.0_

The **Show format pane options** card lets you choose which of the button cards appear in the **Format pane**, so you can hide the ones a report does not use and keep the pane short. All cards are shown by default.

| Setting | Card it shows or hides |
|---|---|
| **Download as Excel file** | The [Export to Excel](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Export-to-Excel) card |
| **Commenting** | The [Commenting](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Commenting) card |
| **Sort by** | The [Sort by](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Sorting-rows-columns) card |
| **Search** | The [Search](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Search-button) card |
| **Group button** | The [Group button](#group-button) card |

Turning a setting OFF only hides the card in the Format pane. It does not turn the feature off: a button that is already enabled stays on the visual, with the settings it had. To remove a button from the visual, turn it off in its own card first, then hide the card.