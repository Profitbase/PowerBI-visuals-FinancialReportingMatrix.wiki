_**#Premium feature**_  

A ragged hierarchy is hierarchy with an uneven number of levels. This however, needs to be faked in Power BI, where tables / dimensions are column based. To fake ragged hierarchies, columns representing intermediate levels in dimensions tables are are usually padded with blanks or the value of the "parent column" is copied to the intermediate column. The effect of this when using a ragged hierarchy in a report, is that when you expand a row, the value of the expanded level is either blank or it matches the parent. This forces the user to expand multiple levels with the seemingly exact same value all the way to the lowest level.  

If you have a ragged hierarchy, you can enable the appropriate option (based on which padding technique you are using) to automatically hide intermediate (padded) levels from the user. For example, if the user expands the root level and level 1-3 are padded, we will automatically expand to level 4 and hide the intermediate levels. 

<img width="307" height="457" alt="image" src="https://github.com/user-attachments/assets/1db1854d-487a-4825-b55c-1f7053be2472" />

#### Hide children matching parent names  
Enable this option if the intermediate columns are padded by copying the values in parent columns to children columns.  

#### Hide blank  
Enable this option if intermediate columns are padded with blank values.

#### Rows with only one child
_From version 9.2.0.0_

If a row has only one child left after the padded levels are hidden, the row is shown without an extra subtotal row and without an expand icon. In earlier versions these rows got an extra subtotal row and an expand icon, and extra total columns could be shown.

Ragged hierarchies can also be combined with [Stepped layout](https://github.com/Profitbase/PowerBI-visuals-FinancialReportingMatrix/wiki/Stepped-layout) from version 9.2.0.0.


### Column Ragged Hierarchies
_Available from version 9.0.0.0._

#### Hide column children matching parents
Use this setting when child nodes repeat the values of their parent nodes.

Example scenario:
| Continent | Country | State | 
| :--- | :--- | :--- | 
| North America | Bermuda | **Bermuda** | 
| North America | USA | New York |
| North America | USA | Texas |

In this scenario, when "Hide column children matching parents" is enabled, the expansion symbol will not appear for Bermuda.

#### Hide column blank
Enable this option if intermediate column levels are padded with blank values. 

Example scenario:
| Continent | Country | State | 
| :--- | :--- | :--- |
| North America | Bermuda |  |
| North America | USA | New York |
| North America | USA | Texas |

In this scenario, when "Hide column blank" is enabled, the expansion symbol will not appear for Bermuda.