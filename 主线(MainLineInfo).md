## 概述
主线是整个波形库中最重要的一部分。以MainLineInfo(基于BaseLineInfo)为核心，提供了一些接口函数可以修改样式。
调用LineChartView的
* `void addMainLine(MainLineInfo mainLineInfo)`添加进主线。

* `void removeMainLine(int index)`删除主线。

## 接口函数

* `void setShowDataDiv(boolean bShowDataDiv);`：设置是否显示数据框。

* `void setHasPoint(boolean hasPoint);`：设置是否显示点。

* `void setHasLine(boolean hasLine);`：设置是否显示线条。

* `void setHorizontalResolution(float horizontalResolution);`：设置水平分辨率。

* `void setInitAViewPointsSum(int initAViewPointsSum);`：设置一个LineChartView里显示多少个点。

* `void setNormalOffsetX(float normalOffsetX);`：无手指触摸时最后一个点离右Y轴的偏移。
