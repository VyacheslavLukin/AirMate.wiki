## 30.06.19 Front end technical debt analysis and refactoring
Refactored:  
* Deleted unnecessary comments  
* Deleted CommonCharts.js file because it wasn't used. Previously, Ilya Mazan wanted to use it to show some kind of chart for all points on the map.
* Factored out getColorBasedOnAQI function to common/Utils for that it was used in 2 files as different functions (PersonalChart.js + PopupComponent.js -> Utils.js)
* Deleted Markers.js - not used anymore (+App.js refactoring)
* Stopped using Heatmap.js in  - current implementation doesn't give any useful information (+ App.js refactoring)
* Left only one layer in the map - clusters (App.js)

To refactor (possibly):  
1. App.js. Now that there's only one layer, there's no need to choose a layer. Front end design and functions should be changed unless new layers will be added or heatmap layer will be used again.
2. App.js. When the mouse is hovering over a station, requests are made every time. It would be faster to save the results of the requests (memoization).