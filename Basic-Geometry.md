
The basic geometry of a chart consists of an outer rectangle which is the limit of the component (aka the JPanel border), and an inner rectangle. The inner rectangle is where the painting of the chart takes place. 

![](https://github.com/oliverwatkins/Iceberg-Charts/blob/master/src/main/resources/diagrams/basicgeomety.PNG)

topOffset, bottomOffset, rightOffset, leftOffset are used to pad the inner rectangle from the outer rectangle. 

The right offset should be large to accomodate the Legend (the default!). Currently the paddings need to be added manually. There is no automatic process.