The Financial Reporting Matrix is certified by Microsoft. This means that the visual is tested by Microsoft to verify 
that it doesn't access external services or resources, and that it follow secure coding patterns and guidelines.

### 1. Hosting model and data  
This section describes how the Visual is hosted and isolated in Power BI, and how data is ingested and managed by the Visual.
Financial Reporting Matrix is a Power BI custom visual. Each custom visual run in an isolate sandbox within a Power BI report page. The isolation model and data flow are described below.

### 2. Hosting model and isolation  
The Visual does not in any way access data or any other type of information outside of the Visual itself, including its hosting environment.  

Each Power BI custom visual is hosted in a dedicated iFrame, meaning it is totally isolated and cannot interact with any outside Power BI feature or function without going through the official Power BI custom visuals API provided by Microsoft.  

A custom visual can not directly interact with other visuals, neither built-in nor other custom visuals. This means that the Visual cannot and will not try to access any type of information or data from other visuals or from the Power BI environment.  

### 3. Networking and data traffic  
The Visual does not make or receive any network calls, and does not share any type of data externally, neither user information nor business data. 

#### 1. Incoming Data
All business data used by, and available to the Visual for building and displaying reports come from the Power BI Data Model and is provided to the Visual by the Power BI query engine using a push model, meaning data is always pushed by the Power BI runtime into the Visual. The Visual does not, and cannot, initiate network calls or requests to access the Data Model. Also, the visual does not make any network calls to request or send data to any other resource. The only exception to this rule is that the Visual can request more data from the same Data Model query when the result of a query exceeds the maximum amount of data Power BI will push to the Visual in one chunk. In this case, the Visual can request to get the next chunk of data until everything has been received.  

#### 2. Local Storage
The Visual does not use the browser localStorage or Power BI Storage API to store or retrieve data in any way.  

#### 3. Exporting data from the visual
The only way to export data from the Visual is by direct user interaction through the Power BI user interface or using screen capture technology. The Visual itself does not have a data export API or feature of any kind.
 

