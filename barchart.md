Bar charts in IcebergCharts are fairly easy to create.

A typical bar chart has a cateogry or enumerable x-axis, as opposed being continuous as in a normal XY Chart.

To create a bar chart you simply need to create a number of **DataPointBar** objects and add them to a **XYBarDataSeries** object.

> 		XYBarDataSeries barSeries = new XYBarDataSeries();
> 		barSeries.add(new DataPointBar("Apple", 98, Color.ORANGE));
> 		barSeries.add(new DataPointBar("Banana", 44, Color.GRAY));
> 		barSeries.add(new DataPointBar("Barley", 40, Color.DARK_GRAY));
> 		barSeries.add(new DataPointBar("Rice", 3, Color.BLUE));
> 		barSeries.add(new DataPointBar("Wheat", 50, Color.RED));
> 		barSeries.add(new DataPointBar("Oranges", 30, Color.BLACK));
> 		barSeries.add(new DataPointBar("Corn", 54, Color.CYAN));
> 		
> 		XYChart barChart = new XYChart(barSeries, "Simple Bar Chart", "Commodity", "Price (USD)");
		


![Simple Example](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar1.png)

All bars in bar chart terminate at zero, so having negatives will mean that the bar goes in the other direction :+1: 


> 		XYBarDataSeries barSeries = new XYBarDataSeries();
> 		barSeries.add(new DataPointBar("Apple", 98, Color.ORANGE));
> 		barSeries.add(new DataPointBar("Banana", 44, Color.GRAY));
> 		barSeries.add(new DataPointBar("Barley", 40, Color.DARK_GRAY));
> 		barSeries.add(new DataPointBar("Rice", -13, Color.BLUE));
> 		barSeries.add(new DataPointBar("Wheat", 50, Color.RED));
> 		barSeries.add(new DataPointBar("Oranges", 30, Color.BLACK));
> 		barSeries.add(new DataPointBar("Corn", 54, Color.CYAN));
> 		
> 		XYChart barChart = new XYChart(barSeries, "Simple Bar Chart With Negatives", "Commodity", "Price Change % (USD)");

![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar2.png)



![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar3.png)


![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar4.png)



![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar5.png)
