The Financial Reporting Matrix is free to use. Some features are premium: see the [list of premium features](Premium-Features-%E2%80%90-Financial-Reporting-Matrix).

You can turn on a premium feature without a license, but a **"Premium feature - Click here for more info"** watermark then covers the table. Add a license and the watermark disappears straight away.

There are two ways to get a license:

| | AppSource license | License key from Profitbase |
|---|---|---|
| **Best for** | Most organizations | Enterprise, Power BI Embedded and Report Server |
| **How you apply it** | Assign it to people. Nothing to paste. | Paste the key into the visual, or feed it from a table |
| **Do report viewers need a license?** | Yes, everyone who opens the report | No, the key is saved in the report |
| **Payment method** | Card | Card or invoice |
| **Minimum number of users** | 1 user | 100 users |

## Buy through AppSource

1. Buy licenses on [Microsoft AppSource](https://appsource.microsoft.com/en-us/marketplace/checkout/WA200000642?exp=ubp8&tab=Overview).
2. Assign them to people. See Microsoft's guide: [How do we assign the licenses?](https://learn.microsoft.com/en-us/power-bi/developer/visuals/licensing-faq#how-do-we-assign-the-licenses-)

That's all. When a licensed person opens the report, the visual unlocks by itself.

> [!NOTE]
> The visual checks your license when the report opens. If a license is assigned to you while the report is open, close the report and open it again.

## Enterprise or Embedded license key

Use this for Power BI Embedded, Power BI Report Server or an Enterprise agreement. AppSource licenses don't work in Embedded or Report Server.

1. Email [pbi.visuals@profitbase.com](mailto:pbi.visuals@profitbase.com) and ask for a license key.
2. In Power BI Desktop or the online editor, select the visual.
3. Open the **Format** pane, expand **License**, and paste the key into **License key**.
4. Save the report.

![The License card in the Format pane](https://github.com/user-attachments/assets/ab4908e8-2d5e-414b-a711-f0e025dfb90f)

**Video: adding the license key**

![Animation: pasting the license key removes the watermark](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/blob/master/assets/Insert%20License.gif)

Each matrix visual has its own **License** card, so add the key to every matrix in the report. To avoid that, [keep the key in a table](#keep-the-key-in-a-table) or use a copy of the visual with the key built in (below).

### Get the visual with your key built in

Download the visual from [profitbase.com](https://profitbase.com/embed-licence-key-in-financial-reporting-matrix/) and enter your key there. Every matrix you add is then licensed automatically.

> [!IMPORTANT]
> Power BI only exports a report to **PDF or PowerPoint** when the visual comes from **AppSource**. If you need those exports, use the AppSource version and paste the key into each visual.

## Keep the key in a table

_Available from version 9.0.0.0_

Store the key once in your data model, for example in OneLake or a database. When the key is renewed, you update it in one place and every visual that uses it gets the new key.

1. Load the key into a table with **one column and one row**. Don't relate it to other tables, so slicers and filters can't remove the row.
2. Select the visual and open the **Build visual** pane.
3. Drag the key column into the **License** bucket.
4. Save the report.

Example: a table called `license` with one column, `key`, and one row.

<img width="488" height="91" alt="A license table with one column and one row" src="https://github.com/user-attachments/assets/8c2b57f5-a64a-424d-9479-95c05c5614a7" />

Drag the `key` column into the **License** bucket:

<img width="326" height="761" alt="The key column in the License bucket" src="https://github.com/user-attachments/assets/83dcfe64-7144-48c6-a126-5b91e08f1c9c" />

The key doesn't show up as a column in the matrix.

> [!TIP]
> The first time the visual reads the key from the table, it also copies it into the **License key** box. The box is checked first. So when you renew, update the table, then **clear the License key box** so the new key is used at once. If you leave the box alone, the visual switches over by itself when the old key expires.

## The watermark is still showing

- **License key:** make sure the whole key is pasted, with no extra spaces, and that it hasn't expired.
- **AppSource:** make sure a license is assigned to *your* account, then reopen the report.
- **License bucket:** make sure the table still has its row and the last refresh worked. Also check that the **License key** box doesn't hold an old key.

Still stuck? Email [pbi.visuals@profitbase.com](mailto:pbi.visuals@profitbase.com).
