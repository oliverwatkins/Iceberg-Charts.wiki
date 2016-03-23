Iceberg Charts allows you to define your own chart grid lines.




> 		ArrayList<XYDataSeries> xySeriesList = new ArrayList<XYDataSeries>();

> 		ArrayList<DataPoint> values = new ArrayList<DataPoint>();
> 		values.add(new DataPoint(5, 30));
> 		values.add(new DataPoint(10, 11));
> 		values.add(new DataPoint(15, 14));
> 		values.add(new DataPoint(20, 5));
> 		values.add(new DataPoint(25, 8));

> 		ArrayList<DataPoint> values2 = new ArrayList<DataPoint>();
> 		values2.add(new DataPoint(5, 2));
> 		values2.add(new DataPoint(10, 33));
> 		values2.add(new DataPoint(15, 6));
> 		values2.add(new DataPoint(20, 14));
> 		values2.add(new DataPoint(25, 17));

> 		XYDataSeries series = new XYDataSeries(values, "");
> 		
> 		XYChart lineChart = new XYChart("Grid Examples", 
> 				"My X Axis", 
> 				"My Y Axis", 
> 				new IntervalStyling(5, new GridLine(Color.GRAY, false, 3), null), 		//first X interval styling
> 				new IntervalStyling(1, new GridLine(Color.LIGHT_GRAY, false, 1), null),	//second X interval styling
> 				null,																	//third X interval styling
> 				new IntervalStyling(5, new GridLine(Color.GRAY, true, 3), null),		//first Y interval styling
> 				new IntervalStyling(1, new GridLine(Color.LIGHT_GRAY, false, 1), null),	//second Y interval styling
> 				null, 																	//third Y interval styling
> 				series);

![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/grid1.PNG)


`		NumericalInterval yInterval1 = new NumericalInterval(0, 10.0, new GridLine(Color.BLACK, false, 1));`
		`NumericalInterval yInterval2 = new NumericalInterval(0, 5.0, new GridLine(Color.GRAY, false, 1));`
		`NumericalInterval yInterval3 = new NumericalInterval(0, 1.0, new GridLine(Color.LIGHT_GRAY, false, 1));`

		`NumericalInterval xInterval1 = new NumericalInterval(0, 10.0, new GridLine(Color.BLACK, false, 1));`
		`NumericalInterval xInterval2 = new NumericalInterval(0, 5.0, new GridLine(Color.GRAY, false, 1));`
		`NumericalInterval xInterval3 = new NumericalInterval(0, 1.0, new GridLine(Color.LIGHT_GRAY, false, 1));`

		
		`YAxis yAxis = new YAxis(new LinearNumericalAxisScalingY(0.0, 100.0, yInterval1, yInterval2, yInterval3), "Y Axis");`
		`XAxis xAxis = new XAxis(new LinearNumericalAxisScalingX(0.0, 100.0, xInterval1, xInterval2, xInterval3), "X Axis");`

		`XYChart lineChart = new XYChart(new ArrayList<DataPoint>(), "Graphpaper", yAxis, xAxis);`

		`return lineChart;`










![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/grid2_graphpaper.PNG)
![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/grid3_xfill.PNG)
![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/grid4_yfill.PNG)
![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/screenshots/grid5_gradiant.PNG)

