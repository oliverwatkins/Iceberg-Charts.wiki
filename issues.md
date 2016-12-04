

* ArrayIndex out of bounds when only one data point showing.

> Exception in thread "AWT-EventQueue-0" java.lang.IndexOutOfBoundsException: Index: 1, Size: 1
> 	at java.util.ArrayList.rangeCheck(Unknown Source)
> 	at java.util.ArrayList.get(Unknown Source)
> 	at com.bluewalrus.chart.d

* Rounding Error - FIXED!

There is no rounding happening on axis. ie. 1.019999999999 
