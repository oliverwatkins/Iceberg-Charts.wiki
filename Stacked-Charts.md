

It is possible to vertically stack charts if they share the same X-Axis.




		//xAxis needs to be shared
		XAxis xAxis = new XAxis(new LinearNumericalAxisScalingX(), "X");
		xAxis.axisScaling.setMinValue(0);
		xAxis.axisScaling.setMaxValue(400);
		
		ArrayList<XYChart> charts = new ArrayList<XYChart>();
		charts.add(getCandleChart(xAxis));
		charts.add(getBarChart(xAxis));
		
		ArrayList<Integer> percentages = new ArrayList<Integer>();
		percentages.add(70);
		percentages.add(30);
		
		StackedXYChart stackedXYChart = new StackedXYChart("Candlestick Chart", charts, percentages);
		


![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestStackedChart3.PNG)



![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestStackedChart2.PNG)