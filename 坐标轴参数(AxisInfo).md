坐标轴控件提供了一些便捷的接口根据隶属于LineChartView的四个宏定义来直接设定，分别是
* `LEFT_AXIS`:左边坐标轴
* `BOTTOM_AXIS`:下边坐标轴
* `RIGHT_AXIS`:右边坐标轴
* `TOP_AXIS`:上边坐标轴

另外用户可以调用
`void setAxisInfo(int whichAxis, AxisInfo axisInfo);`:将控件中的坐标轴实例替换成用户自己设定的坐标轴实例

### 接口函数
* `void setAxisColor(int color);`: 统一设置坐标轴的颜色
* `void setAxisColor(int whichAxis, int color);`: 设置单个坐标轴的颜色
* `void setAxisWidth(float width);`: 统一设置坐标轴的宽度
* `void setAxisWidth(int whichAxis, float width);`: 设置单个坐标轴的宽度
* `void setAxisHasData(boolean hasData);`: 统一设置坐标轴初始化时是否拥有数据
* `void setAxisHasData(int whichAxis, boolean hasData);`: 设置单个坐标轴是否拥有数据
* `void setAxisTitle(int whichAxis, String strTitle);`: 设置单个坐标轴标题
* `void setAxisVisibility(boolean visibility);`: 统一设置坐标轴是否可见
* `void setAxisVisibility(int whichAxis, boolean visibility);`: 设置单个坐标轴是否可见
* `void setYRange(float min, float max);`: 设置y轴范围，不在针对哪个坐标轴进行依赖，默认以左Y轴和下x轴作为依赖，以后的依赖再重新考虑是否设置
* `void setAxisTextSize(int which, float textSize);`: 设置单个坐标轴字体大小
* `void setAxisTextColor(int textColor);`: 统一设置坐标轴字体颜色
* `void setAxisTextColor(int which, int textColor);`: 设置单个坐标轴的字体颜色
* `void setAxisAutoText(boolean autoText);`: 统一设置是否允许坐标轴自动调整
* `void setAxisAutoText(int index, boolean autoText);`: 设置单个坐标轴是否允许自动调整