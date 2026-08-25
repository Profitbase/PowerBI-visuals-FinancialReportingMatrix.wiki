# Search

_Available from version 9.1.x.x_

Search helps report viewers find rows in large or deeply nested matrices. It can match both row
labels and values in leaf or custom cells.

## Enable search

1. Select the visual and open **Format visual**.
2. Open **Search** and turn it on.
3. Configure the button position, size, border, background, and automatic-hide behavior as needed.

![Search toggle in format pane](https://github.com/user-attachments/assets/05634e0c-ff06-4e1d-a5fb-4ebce62ecd01)

## Run a search

1. Click the Search button on the visual.
2. Enter text, a number, or a percentage.
3. Select **Apply**.

Search checks:

- Row labels, without case sensitivity.
- Values in leaf and custom cells.
- Numeric values, including a small comparison tolerance.
- Percentage input.
- Display scaling and the cell's resolved format.
- The report's decimal and thousand separators.

When a child row matches, the visual keeps its ancestors visible and automatically expands the
path needed to reveal the result.

![Search results in the matrix](https://github.com/user-attachments/assets/f4950c4d-2990-4b72-9064-9e6f4376204b)

> [!NOTE]
> With native **Drill Down**, Power BI sends only the levels currently loaded for the active drill
> position. Search cannot match rows that are not present in that data view.

## Clear a search

Select **Reset search** to remove the filter and return to the full table.

![Reset to default](https://github.com/user-attachments/assets/f0467fdb-fc84-40cc-8ca4-043f02c0d04d)

