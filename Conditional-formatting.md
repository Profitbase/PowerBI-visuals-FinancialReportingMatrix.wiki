
## Row header conditions
_Available from version 9.2.0.0_

You can apply formatting to values based on the name of the row they are on. This makes it easy to highlight specific report lines, such as "Gross profit" or every row that contains "Total", without writing a formula.

To format values based on the row header, follow these steps:

1. Ensure you are in Edit mode.

2. Right-click the column header and choose **Add conditional formatting**.

3. In the formatting pane under the **Conditions** section, select **Row header** from the dropdown.

4. Choose a rule and the row(s) it should match:
   * **Is** / **Is not:** Pick the row from the row list. The list shows the full row hierarchy, so you can pick a row on any level. **Is** formats only the row you picked, and **Is not** formats every row except it.
   * **contains**, **does not contain**, **starts with**, **does not start with**, **ends with** and **does not end with:** Type the text to match. The rule is checked against the name of every row, so all rows with a matching name are formatted.

5. Choose your formatting style and click **Apply**.

### Row header conditions with Measure placement "In rows"

Row header conditions also work when **Measure placement** is set to **In rows**. When you pick a row with **Is** or **Is not**, a second dropdown appears next to the row list. Leave it on **All measures** to format every measure row under the picked row, or select one measure to format only that measure row.

### Things to note

* **Row header** is only available under **Add conditional formatting**. It is not available for column header formatting (**Apply to** Column headers), or when the formatting is added to a custom column.
* The **Row grand total** row is only listed when **Row grand total** is turned on.

***


## Apply formatting to column headers:

Add conditional formatting, and select "Apply to" Column headers. Then select the condition, and select the formatting.

<img width="1253"  alt="image" src="https://github.com/user-attachments/assets/9344e6b7-86ff-4e18-a3c7-cd27634944de" />



## Color scales:

In "Formatting type", select "Color scale" and which type of scale:

Diverging lets you pick two colors, and a number of ranges:

<img width="1253"  alt="image" src="https://github.com/user-attachments/assets/28d438c4-6423-485e-9f19-626cd0e7f0b4" />



Sequential lets you pick a number of color ranges and a color palette. Then select where the formatting should be applied; Font or Background: 

<img width="1253"  alt="image" src="https://github.com/user-attachments/assets/aca32276-fa4a-41b3-a801-ddab19e775be" />





***



## Using Row Options as conditions:

The conditions field has new options where you can chose to apply a formatting to cells based on selected row options:

![image](https://github.com/user-attachments/assets/563d13f5-f6c1-408f-a68e-fa3f116cd00f)

![image](https://github.com/user-attachments/assets/b352ed04-0dc5-41d2-88ff-a41280db441a)




## Improved formatting 

Youtube tutorial:

[![Watch the video](https://img.youtube.com/vi/Qxf4rWwtdoE/0.jpg)](https://www.youtube.com/watch?v=Qxf4rWwtdoE)


#### Adding a second condition

Click **Add Optional Condition** and choose either **Add Condition** (a second condition built from the dropdowns) or **Add Formula Condition** (a condition written as a formula). Then choose **AND** or **OR** to combine the two conditions.

In a formula condition:

- Click the columns in the table to insert them. Do not type column names or IDs.
- Write numbers without a thousands separator: `1022`, not `1,022`.

If you don't, the condition matches nothing and the rule doesn't format any cells.




New conditional formatting pane and options:

You can now name the step, so it's easier to find the correct formatting step, should you want to alter it.
"Apply to" will show which measure or column this is applied to.
Column Hierarchy levels will decide where the formatting should be applied: values, totals or both.
Conditions are more flexible than before. You can also add additional conditions.

Appyly style has been updated.

Selecting "Default" will allow you to chose the normal custom1 to custom 6.


![image](https://github.com/user-attachments/assets/04267bf9-1cc2-4435-9b65-70cdf3b1cc2b)


By selecting "Custom" you are free to format as you please:

![image](https://github.com/user-attachments/assets/241a426b-263f-4cd9-a849-d6e39904d6d2)





***


You can apply conditional formatting to Value columns from the data model, subtotal columns, and custom columns by right-clicking their headers and choosing “Add conditional formatting”.

To apply conditional formatting to a column, perform the following 3 steps:

1. Ensure you are in edit mode.
2. Right-click the column header and choose “Add conditional formatting”.
3. Set the conditions and choose the style(s).

**Step 1**

![Enter edit mode](https://profitbasedocs.blob.core.windows.net/pbireportingmatrix/ConditionalFormatting1.png)

**Step 2**

![Right click column and choose “Add conditional formatting”](https://profitbasedocs.blob.core.windows.net/pbireportingmatrix/ConditionalFormatting2.png)

**Step 3**

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/e423b4e3-4bab-49a6-9540-2ddd91f8ba6a" />

## Conditional Formatting using column index

You can now apply formatting to a column based on its position (column index) rather than its name or data binding. This ensures your column formatting remains intact even if the column's name or underlying data changes over time.

To apply formatting based on the column index, follow these steps:

1. Ensure you are in Edit mode.

2. Right-click the column header and choose **Add conditional formatting**. *(Note: Do not use "Add column conditional formatting", as the index option is only valid for standard conditional formatting).*

3. In the formatting pane under the **Conditions** section, select **Column Index** from the dropdown.

4. Once **Column Index** is selected, the visual will temporarily display zero-based index numbers (0, 1, 2, 3...) above the columns to help you easily identify the correct position.

5. Indicate your condition range (e.g., greater than, equals) using the provided index numbers.

6. Choose your formatting style and click **Apply**. The formatting will only be applied to columns that match your index criteria for the selected measure.

In the example below, we apply custom1 style to the first quarter in the current context:

<img width="1253"  alt="image" src="https://github.com/user-attachments/assets/b6f26245-05c1-420d-8949-11c69096f9ce" />

If the end user filters the report page to only show Q3 and Q4, the style will be applied to Q3, as it has column index 0:

<img width="878" height="517" alt="image" src="https://github.com/user-attachments/assets/b859e9ae-0c4d-4411-8eff-8dc3e8fed10e" />

### How Indexing Works (Rules & Scenarios)

The column index feature follows strict rules to ensure consistent layout formatting:

* **Lowest level formatting:** The system assigns a zero-based index (starts at 0) to each visible column on the lowest level, counting from left to right, linked to the selected measure.
* **Custom columns are excluded:** Any custom columns you have added are skipped and not included in the indexation count.
* **Hidden columns are included:** If there are hidden columns in your dataset, the system still counts them in the background calculation to maintain stable indexing.
* **Collapsed column groups:** If you use column expansion and a group is collapsed, the system still calculates the index of the collapsed columns. However, it will only visually show the user the indexes for the columns that remain visible.
* **Column hierarchy levels (Totals):** When configuring the formatting, pay attention to the **Column hierarchy levels** setting. Even though a Total column gets an index number (shown in the UI), the formatting will only apply if the hierarchy level is set to include Totals (e.g., **Values and Totals** vs just **Values**).
* **Measures above columns Layout:** If your visual is configured with "Measures above columns", the system calculates the measure index based on the default positioning, but the visual will display the column index number next to the lowest level value instead of above the header.
