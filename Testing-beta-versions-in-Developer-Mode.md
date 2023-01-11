To test it, without having it affecting any other reports you have, I would recommend turning on Developer Mode in Power BI, and then importing the visual from file. Then the visual will only exist in one report for testing. When you close and reopen the current report, it will revert back to the AppSource version.

Turn on Developer Mode, and Import Visual From File

image

Then select the downloaded visual file.

NB:

If you find any bugs, or anything in your existing reports should break, please let us know in the comments or @ [pbi.visuals@profitbase.com](mailto:pbi.visuals@profitbase.com)
If anything breaks, close your report without saving, and all should be fine once you reopen the report.
Developer mode is a temporary setting, that will reset once you close your report.
If all works as expected, you can upload the same visual file to Org.Store:
https://docs.microsoft.com/en-us/power-bi/admin/organizational-visuals#add-a-visual-from-a-file