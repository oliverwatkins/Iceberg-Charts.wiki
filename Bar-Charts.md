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

All bars in bar chart terminate at zero, so having negatives will mean that the bar goes in the other direction : 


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

The way IcebergCharts works is that it fits the data based on a certain padding value. In the first example, maybe it is desired to fix the y axis from zero to 100. It is possible to do this by setting the these values to the axis object : 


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

It is possible to add a gradient effect on the bars, which basically means that colors are set on the bars based on the value of the bar between two predefined colors. This can be configured on the BarDisplayOptions object which is then applied to the bar series data like so :


> 		XYBarDataSeries barSeries = new XYBarDataSeries();
> 		barSeries.add(new DataPointBar("a", 11));
> 		barSeries.add(new DataPointBar("b", 14));
> 		barSeries.add(new DataPointBar("c", 7));
> 		barSeries.add(new DataPointBar("d", 30));
> 		barSeries.add(new DataPointBar("x", 14));
> 		barSeries.add(new DataPointBar("y", 11));
> 		barSeries.add(new DataPointBar("z", 41));

> 		BarDisplayOptions barDisplayOptions = new BarDisplayOptions();
> 		
> 		barDisplayOptions.setGradiantRule(new GradiantRule(0, 100, Color.BLUE, Color.RED));
> 		
> 		barSeries.setUpBarDisplayOptions(barDisplayOptions);
> 		
> 		XYChart barChart = new XYChart(barSeries, "Simple Bar Chart (Gradient Color)", "Commodity", "Price Change % (USD)");




![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar4.png)


		XYBarDataSeries barSeries = new XYBarDataSeries();
		barSeries.add(new DataPointBar("a", 11));
		barSeries.add(new DataPointBar("b", 14));
		barSeries.add(new DataPointBar("c", 7));
		barSeries.add(new DataPointBar("m", 14));
		barSeries.add(new DataPointBar("n", 37));
		barSeries.add(new DataPointBar("o", 4));
		barSeries.add(new DataPointBar("p", -14));
		barSeries.add(new DataPointBar("q", -54));
		barSeries.add(new DataPointBar("t", -41));
		barSeries.add(new DataPointBar("u", -13));
		barSeries.add(new DataPointBar("v", 2));
		barSeries.add(new DataPointBar("w", 3));
		barSeries.add(new DataPointBar("x", 14));
		barSeries.add(new DataPointBar("z", 41));
		
		BarDisplayOptions barDisplayOptions = new BarDisplayOptions();
		
		barDisplayOptions.positiveColor = Color.DARK_GRAY;
		barDisplayOptions.negativeColor = Color.LIGHT_GRAY;
		
		barSeries.setUpBarDisplayOptions(barDisplayOptions);
		
		XYChart barChart = new XYChart(barSeries, "Simple Bar Chart (+/- Color)", "Commodity", "Price Change % (USD)");

It is possible to define two different colors based on whether or not a value is positive or negative. Again using the BarDisplayOptions object you can set these two colors :

> 		XYBarDataSeries barSeries = new XYBarDataSeries();
> 		barSeries.add(new DataPointBar("a", 11));
> 		barSeries.add(new DataPointBar("b", 14));
> 		barSeries.add(new DataPointBar("c", 7));
> 		barSeries.add(new DataPointBar("m", 14));
> 		barSeries.add(new DataPointBar("n", 37));
> 		barSeries.add(new DataPointBar("o", 4));
> 		barSeries.add(new DataPointBar("p", -14));
> 		barSeries.add(new DataPointBar("q", -54));
> 		barSeries.add(new DataPointBar("t", -41));
> 		barSeries.add(new DataPointBar("u", -13));
> 		barSeries.add(new DataPointBar("v", 2));
> 		barSeries.add(new DataPointBar("w", 3));
> 		barSeries.add(new DataPointBar("x", 14));
> 		barSeries.add(new DataPointBar("z", 41));
> 		
> 		BarDisplayOptions barDisplayOptions = new BarDisplayOptions();
> 		
> 		barDisplayOptions.positiveColor = Color.DARK_GRAY;
> 		barDisplayOptions.negativeColor = Color.LIGHT_GRAY;
> 		
> 		barSeries.setUpBarDisplayOptions(barDisplayOptions);
> 		
> 		XYChart barChart = new XYChart(barSeries, "Simple Bar Chart (+/- Color)", "Commodity", "Price Change % (USD)");




![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/bar5.png)