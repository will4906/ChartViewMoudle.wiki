## 概述
DataPoint作为MainLine上数据的抽象集合。可供用户进行数据样式的设置。
调用LineChartView的
`void addPoint(int index, DataPoint dataPoint)`
将数据添加进相应的MainLine里面.
## 接口函数

* `void setYData(float YData)`：设置对应Y轴的数据

* `void setXData(String XData)`:设置对应X轴的数据

* `void setShowXData(boolean showXData)`：设置是否显示x轴的数据

* `void setColor(int color)`：设置点的颜色，因为算法问题，建议和MainLine的颜色设置一样。

* `void setRadius(float radius)`：设置点的半径