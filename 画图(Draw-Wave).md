## 概述
画图需要先添加数据范围，然后添加主线，再启动画点函数即可。

## 设置范围
`void setYRange(float min, float max);`：调用此函数设置Y轴的数据范围，目前仅支持左边y轴数据的设置。

## 添加主线
关于主线的各种操作详见[MainLineInfo](https://github.com/will4906/ChartViewMoudle/wiki/%E4%B8%BB%E7%BA%BF(MainLineInfo))。

## 添加数据
关于主线上的数据操作详见[DataPoint](https://github.com/will4906/ChartViewMoudle/wiki/%E6%95%B0%E6%8D%AE(DataPoint))。

## 呈现图像
最后调用 LineChartView的`void drawWave()`更新图像。