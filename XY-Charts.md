XY Charts are the what most charts are based on.

We saw in the 'Getting Started..' section how to quickly and easily create an XY Charts with lines and points.




## Scatter Chart

Here is an example of a scatter chart. A scatter chart is just a standard XY-chart that does not have a line defined in its XYDataSeries. Notice below that there is a null set for the line in the following XYDataSeries.

> 		XYDataSeries series = new XYDataSeries(new UIPointCircle(Color.RED, 4), null, "1994");

A four pixel diameter circle has been defined instead.


![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestDataXY_Scatter.png)





> 		ArrayList<XYDataSeries> xySeriesList = new ArrayList<XYDataSeries>();

> 		ArrayList<DataPoint> values = new ArrayList<DataPoint>();
> 		ArrayList<DataPoint> values2 = new ArrayList<DataPoint>();

> 		XYDataSeries series = new XYDataSeries(
> 				new UIPointCircle(Color.RED, 4), null, "1994");

> 		series.dataPoints = getData1();

> 		XYDataSeries series2 = new XYDataSeries(
> 				new UIPointCircle(Color.ORANGE, 4), null, "1995");

> 		series2.dataPoints = getData2();

> 		xySeriesList.add(series);
> 		xySeriesList.add(series2);
> 		XYChart chart = new XYChart("Sea Lion Height versus Weight", 
> 			"Length (inches)", "Weight (kg)", xySeriesList);
> 		
> 		chart.yAxis.turnOffGridLines();
> 		chart.xAxis.turnOffGridLines();
> 		
> 		chart.setTitleFont(new Font("Ariel", Font.PLAIN, 24));
> 		chart.setTitle("Sea Lion Height versus Weight");






asdfasdf
