### 简述
自定义的背景线由BgLineInfo的实例来表示，用户可根据所提供的的接口函数，自行设定线条的样式。未来将提供更加完善的接口。
BgLineInfo继承自BaseLineInfo。

### 接口函数（set方法基本配套同名get方法）
* 自身接口
    * `void setDirection(int direction);`：

    设置背景线的方向，目前仅支持两个参数 `BGLINE_VERTICAL`和`BGLINE_HORIZONTAL`分别为竖直方向，水平方向。其中竖直方向还有些参数未完善。

    * `void setLinePos(float linePos);`：

    设置背景线的位置，受左边坐标轴和下边坐标轴的范围影响。同时根据direction确定受哪个坐标轴影响。

    * `void setIsDotted(boolean isDotted);`：

    设置是否为虚线，false不是，true是。

    * `void setStrTitle(String strTitle);`：

    设置背景线标题，可以为任意字符串，但是需考虑字符串所占的宽度。

    * `viod setTitlePos(int titlePos);`：

    设置标题的位置，受direction影响，取值为`LEFT_AXIS`或`RIGHT_AXIS`,和`TOP_AXIS`或`BOTTOM_AXIS`。

    * `void setTextColor(int textColor);`：

    设置文字的颜色。

    * `void setTextSize(float textSize);`：

    设置文字的大小。

    * `void setTextPaint(Paint textPaint);`：

    直接设置文字的画笔。
* 父类(BaseLineInfo)接口
    
    * `void setPaint(Paint paint);`：

    直接设置背景线的画笔。

    * `void setLineWidth(float lineWidth);`：

    设置背景线的宽度。

    * `void setLineColor(int lineColor);`：

    设置背景线的颜色。

    * `void setIsDotted(boolean bIsDotted);`:

    设置背景线是否为虚线

    * `void setVisibility(boolean visibility);`：

    设置背景线是否可见。

