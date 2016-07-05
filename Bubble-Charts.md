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
