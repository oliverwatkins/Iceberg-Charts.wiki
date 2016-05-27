

It is possible to vertically stack charts if they share the same X-Axis.


> 	public Chart getChart() {

> 		//xAxis needs to be shared
> 		XAxis xAxis = new XAxis(new LinearNumericalAxisScalingX(), "X");
> 		xAxis.axisScaling.setMinValue(0);
> 		xAxis.axisScaling.setMaxValue(100);
> 		
> 		ArrayList<XYChart> charts = new ArrayList<XYChart>();
> 		charts.add(getTopChart(xAxis));
> 		charts.add(getScatterChart(xAxis));
> 		charts.add(getBarChart(xAxis));
> 		
> 		
> 		ArrayList<Integer> percentages = new ArrayList<Integer>();
> 		percentages.add(40);
> 		percentages.add(30);
> 		percentages.add(30);
> 		
> 		StackedXYChart stackedXYChart = new StackedXYChart("Three random charts with same X Axis", charts, percentages);
> 		
> 		
> 		return stackedXYChart;
> 	}
> 	public XYChart getTopChart(XAxis xAxis) {
> 		
> 		
> 		XYChart xy = (XYChart)new TestDataBar_5_PosNegColor().getChart();
> 		xy.xAxis = xAxis;
> 		return xy;

> 	}
> 	
> 	public XYChart getBarChart(XAxis xAxis) {
> 		
> 				
> 		XYChart xy = (XYChart)new TestDataXY_SineCurve().getChart();
> 		xy.xAxis = xAxis;
> 		return xy;

> 	}
> 	
> 	public XYChart getScatterChart(XAxis xAxis) {
> 		
> 		XYChart xy = (XYChart)new TestDataXY_Scatter().getChart();
> 		xy.xAxis = xAxis;
> 		return xy;

> 	}


![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestStackedChart3.PNG)



![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestStackedChart2.PNG)