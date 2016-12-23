* `setDirection(int direction);`：

设置背景线的方向，目前仅支持两个参数 `BGLINE_VERTICAL`和`BGLINE_HORIZONTAL`分别为竖直方向，水平方向

* `setStrTitle(String strTitle);`：

设置背景线标题，可以为任意字符串，但是需考虑字符串所占的宽度。

* `setTitlePos(int titlePos);`：

设置标题的位置，受direction影响，取值为`LEFT_SCALE`或`RIGHT_SCALE`,和`TOP_SCALE`或`BOTTOM_SCALE`。

* `setTextColor(int textColor);`：

设置文字的颜色。

* `setTextSize(float textSize);`：

设置文字的大小。

* `setLinePos(float linePos);`：

设置背景线的位置，受左边坐标轴和下边坐标轴的范围影响。同时根据direction确定受哪个坐标轴影响。

* `setIsDotted(boolean isDotted);`：

设置是否为虚线，false不是，true是。