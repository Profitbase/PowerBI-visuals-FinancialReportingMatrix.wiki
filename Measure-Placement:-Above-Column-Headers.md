## Select where you want to place your measures
_(Available from v7.1)_

### Default:
* Default view is below column headers, where each measure repeats itself under each new column header name:

![image](https://user-images.githubusercontent.com/82056309/226594444-703c6060-3387-4e06-b64b-2357dfc72856.png)


### New:
* New view available is Above Columns, where each column header is repeated under each measure:

![image](https://user-images.githubusercontent.com/82056309/226594573-103da42b-fec2-421c-af34-7a40545982ee.png)


This setting is found in the Values section of the Format pane:

![image](https://user-images.githubusercontent.com/82056309/226594843-9e401c53-fe22-4502-a96b-9d47f2451744.png)




## Important to note!

### Only one measure:
If you only add one measure, the view will look the same, both for _Default _and _Above Columns_ because the measure name is not visible then:

![image](https://user-images.githubusercontent.com/82056309/226595339-90bd91b7-4d1b-43c3-aacc-9143f26c4fcb.png)

### Each Measure Placement has it's own set of Applied Steps:

If you apply steps in one Measure Placement, e.g. add custom rows, or apply conditional formatting. Those steps will only be applied in the Measure Placement they are made in.

If you later decide to change Measure Placement, from _Default _to __Above Columns__, then those steps will no longer be active:

In Default Measure Placement, I have added a custom column, as you can see in the applied steps. The column itself i highlighted in Yellow:

![image](https://user-images.githubusercontent.com/82056309/226596548-4ec74b29-ef6c-482e-b456-c3daaf1509a3.png)

By changing Measure Placement to _Above Columns _ the column, and other applied steps, disappears:
![image](https://user-images.githubusercontent.com/82056309/226596727-3fe4f40c-bb68-4bd7-b764-990fd29f67bc.png)

By changing back to _Default_, it reappears:
![image](https://user-images.githubusercontent.com/82056309/226596939-ee83ebae-4f5e-4d38-860d-2fcb085a8841.png)

This is made by design, so please chose your layout before you start adding steps.
If not, you might have to do it twice.



## Known issue that we are working on improving before final release of v7.1:

When hiding columns in this view, the header does not change size accordingly:
![image](https://user-images.githubusercontent.com/82056309/226913622-3e594ef4-2cb2-4619-bd79-c4dd5a0bf6ce.png)

![image](https://user-images.githubusercontent.com/82056309/226913733-23bc7aaa-5d3a-4566-94d9-6dc2714be677.png)



