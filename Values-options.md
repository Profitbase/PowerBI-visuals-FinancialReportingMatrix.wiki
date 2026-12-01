* [Scale units (#Premium feature)](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Scale-units)   
* [Negative values formatting](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Negative-values-formatting)  
* [Zero values format](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Zero-values-format)
* [Default formatting](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Default-formatting) 
* [Column ID timezone](#column-id-timezone)

## Column ID timezone
_Available from version 9.2.0.0_

Column calculations and conditional formatting on date columns (for example a column per month) are linked to the column's ID. In versions before 9.2, the ID of a date column included the timezone of the computer the calculation was created on. When the report was opened in another timezone, the IDs did not match, and the calculations and formatting on those columns were not applied.

**New reports** get timezone-independent date columns automatically. You don't need to do anything.

**Existing reports** that already have calculations or conditional formatting on date columns keep the old column IDs. If these stop applying for users in another timezone, set the timezone the calculations were created in:

1. Select the visual and open **Values** in the **Format pane**.
2. Under **Options**, find **Column ID timezone**.
3. Select the timezone the calculations were created in.

The list shows **Default** and the timezones found in the report's existing calculations, for example _Central European Standard Time (GMT+0100)_. The setting is only shown for reports that have calculations on date columns from before version 9.2.