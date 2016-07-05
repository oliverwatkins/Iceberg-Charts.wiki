Bubble Charts are a type of XY-Chart with an added dimension, namely the datapoints size or radius of the bubble.


![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestDataBubble_1_guns.PNG)


```
        ArrayList<XYDataSeries> xySeriesList = new ArrayList<XYDataSeries>();

        ArrayList<DataPoint> values = new ArrayList<DataPoint>();

        //homicide
        values.add(new DataPointWithMagnitude("Alabama", 51.70, 2.8, 4779736));
        values.add(new DataPointWithMagnitude("Alaska", 57.80, 2.7, 710231));
        values.add(new DataPointWithMagnitude("Arizona", 31.10, 3.6, 6392017));
        values.add(new DataPointWithMagnitude("Arkansas", 55.30, 3.2, 2915918));

SNIP!!!

        values.add(new DataPointWithMagnitude("Washington", 33.10, 1.4, 6724540));
        values.add(new DataPointWithMagnitude("West Virginia", 55.40, 1.5, 1852994));
        values.add(new DataPointWithMagnitude("Wisconsin", 44.40, 1.7, 5686986));
        values.add(new DataPointWithMagnitude("Wyoming", 59.70, 0.9, 563626));

        XYDataSeries series = new XYDataSeries(values, new UIPointBubble(Color.BLUE),
                null, "1994");

        YAxis yAxis = new YAxis(new LinearNumericalAxisScaling(0.0, 10.0, 1.0, null, null), "No. of Homicides per 100,000 ");
        XAxis xAxis = new XAxis(new LinearNumericalAxisScaling(0.0, 100.0, 50.0, 10.0, null), "Gun Ownership (%)");

        xySeriesList.add(series);

        double factor = 0.000005;

        XYChart chart = new XYChart(xySeriesList, yAxis, xAxis, factor);
     
        chart.setSize(900, 650);

        chart.rightOffset = 200;

        chart.setTitleFont(new Font("Ariel", Font.PLAIN, 24));
        chart.setTitle("Gun Ownership versus Homicide Rate");

```

### Many series..

Of course bubble series can be treated as any other XY data series. The following example uses two bubble series :

![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/showcase/screenshots/TestDataBubble_2_series.PNG)


```
        ArrayList<XYDataSeries> xySeriesList = new ArrayList<XYDataSeries>();

        ArrayList<DataPointWithMagnitude> values = new ArrayList<DataPointWithMagnitude>();
        ArrayList<DataPointWithMagnitude> values2 = new ArrayList<DataPointWithMagnitude>();

        values.add(new DataPointWithMagnitude(15, 12, 40));
        values.add(new DataPointWithMagnitude(40, 20, 50));
        values.add(new DataPointWithMagnitude(90, 89, 110));
        values.add(new DataPointWithMagnitude(210, 110, 110));
        values.add(new DataPointWithMagnitude(230, 130, 24));
        values.add(new DataPointWithMagnitude(250, 110, 80));
        values.add(new DataPointWithMagnitude(280, 150, 150));
        values.add(new DataPointWithMagnitude(290, 180, 111));
        values.add(new DataPointWithMagnitude(300, 110, 123));
        values.add(new DataPointWithMagnitude(312, 120, 79));
        values.add(new DataPointWithMagnitude(344, 20, 12));
        values.add(new DataPointWithMagnitude(378, 80, 55));
        values.add(new DataPointWithMagnitude(400, 60, 66));
        

        values2.add(new DataPointWithMagnitude(15, 22, 20));
        values2.add(new DataPointWithMagnitude(40, 30, 70));
        values2.add(new DataPointWithMagnitude(90, 99, 60));
        values2.add(new DataPointWithMagnitude(210, 140, 87));
        values2.add(new DataPointWithMagnitude(300, 110, 12));
        values2.add(new DataPointWithMagnitude(350, 175, 76));
        values2.add(new DataPointWithMagnitude(370, 134, 40));
        values2.add(new DataPointWithMagnitude(400, 349, 80));

        XYDataSeries<DataPointWithMagnitude> series = new XYDataSeries<DataPointWithMagnitude>(values, new UIPointBubble(Color.BLUE), null, "Series 1");
        XYDataSeries<DataPointWithMagnitude> series2 = new XYDataSeries<DataPointWithMagnitude>(values2, new UIPointBubble(Color.ORANGE), null, "Series 2");

        NumericalInterval i1 = new NumericalInterval(5, 50.0, new GridLine(Color.WHITE, false, 1));
        NumericalInterval i2 = new NumericalInterval(2, 10.0, null);
        
        YAxis yAxis = new YAxis(new LinearNumericalAxisScaling(-44.0, 400.0, i1, i2, null), "Y Axis");
        XAxis xAxis = new XAxis(new LinearNumericalAxisScaling(-12.0, 400.0, i1, i2, null), "X Axis");

        xySeriesList.add(series);
        xySeriesList.add(series2);

        XYChart chart = new XYChart(xySeriesList, yAxis, xAxis, 15);

        chart.setSize(700, 400);
        
        chart.rightOffset = 200;

        chart.setTitleFont(new Font("Ariel", Font.PLAIN, 24));
        chart.setTitle("Two Series Bubble Chart");
        
        chart.setChartBackground(Color.LIGHT_GRAY);

```

