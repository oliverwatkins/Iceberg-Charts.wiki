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

The way IcebergCharts works is that it fits the data based on a certain padding value. In the first example, maybe it is desired to fix the y axis from zero to 100. It is possible to do this by setting the these values to the axis object :+1: 


> 		XYBarDataSeries barSeries = new XYBarDataSeries();
> 		barSeries.add(new DataPointBar("Apple", 98, Color.ORANGE));
> 		barSeries.add(new DataPointBar("Banana", 44, Color.GRAY));
> 		barSeries.add(new DataPointBar("Barley", 40, Color.DARK_GRAY));
> 		barSeries.add(new DataPointBar("Rice", 3, Color.BLUE));
> 		barSeries.add(new DataPointBar("Wheat", 50, Color.RED));
> 		barSeries.add(new DataPointBar("Oranges", 30, Color.BLACK));
> 		barSeries.add(new DataPointBar("Corn", 54, Color.CYAN));
> 		
> 		XYChart barChart = new XYChart(barSeries, "Simple Bar Chart (Axis Set)", "Commodity", "Price (USD)");

> 		barChart.yAxis.setMinValue(0);
> 		barChart.yAxis.setMaxValue(100);



![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar3.png)


![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar4.png)



![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar5.png)