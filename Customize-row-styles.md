You can customize both rows from the Power BI data model and custom subtotal rows.

## Apply a style to one row

1. Enter **Edit mode**.
2. Right-click the row and choose **Update row style**.
3. Select a built-in or custom style in the editor above the column headers.
4. Optionally select a format string for the row.
5. Apply the change.

The visual supports the built-in Total, Subtotal, KPI, Bold, Overline, and Underline styles, plus
six reusable custom slots: **Custom 1** through **Custom 6**.

If you select a custom style that has not been configured yet, the visual shows a warning in the bottom-right corner: _"This option is not configured yet. Please set it up in the configuration panel."_ Define that style in the matching Style card in the Power BI Format pane, or supply it through a report theme.

Applied steps run in order. A later column or conditional-formatting step can override a row style
for the cells where the two overlap.


![Enter edit mode](https://profitbasedocs.blob.core.windows.net/pbireportingmatrix/CustomizeRowStyles1.png)

![Right click row and choose “Update row style”](https://profitbasedocs.blob.core.windows.net/pbireportingmatrix/CustomizeRowStyles2.png)

![Set the style and optionally the format](https://profitbasedocs.blob.core.windows.net/pbireportingmatrix/CustomizeRowStyles3.png)

## Update multiple rows

_Available from version 8.3_

In Edit mode, hold **Ctrl** while selecting row headers to select multiple rows. Right-click one of the selected rows and apply the required row-style change.

<img width="565" height="342" alt="Select multiple rows" src="https://github.com/user-attachments/assets/af527bcb-8ec3-4872-8309-ff47abef8d1f" />

<img width="1289" height="439" alt="Apply a style to multiple rows" src="https://github.com/user-attachments/assets/e74d3d09-c2fe-4ceb-8ba5-c4f24e3b1400" />

<img width="306" height="101" alt="Grouped Applied step" src="https://github.com/user-attachments/assets/9f798ef0-70fc-49ac-a3f8-a9126f995c62" />

The resulting Applied step contains all affected rows. Because these calculations form a group, moving the step moves the entire group, and deleting it removes the change from every row in the group.