此章节主要涵盖了关于背景的绘制

### 背景样式(主要继承了View的方法)
* `void setBackgroundColor(int color);`：设置背景色
* `void setBackground(Drawable drawable);`： 设置背景图片
* `void setBackgroundResource(int resid);`： 设置背景资源

### 背景线(BgLineInfo)
* 自定义背景线
    * 欲添加背景线需要先定义一个BgLineInfo，然后对背景线进行描述

             BgLineInfo bgLineInfo = new BgLineInfo();

    * 详细背景线的参数设置见[BgLineInfo]    (https://github.com/will4906/ChartViewMoudle/wiki/%E8%87%AA%E5%AE%9A%E4%B9%89%E8%83%8C%E6%99%AF%E7%BA%BF%E7%9A%84%E5%8F%82%E6%95%B0(BgLineInfo))。

    * 最后将背景线添加至控件中。

             lineChartView.addBackgroundLine(bgLineInfo);

* 使用默认背景线(DefaultBgLine)

    * `void useDefaultBackgroundLines(boolean use);`： true使用，false不使用

    * 详细默认背景线参数设置见[DefaultLineInfo](https://github.com/will4906/ChartViewMoudle/wiki/%E9%BB%98%E8%AE%A4%E8%83%8C%E6%99%AF%E7%BA%BF%E7%9A%84%E5%8F%82%E6%95%B0%E8%AE%BE%E7%BD%AE(DefaultBgLine))

### 坐标轴(AxisInfo)
坐标轴实例已经在控件中封装完成。用户只需根据坐标轴指定宏定义设定即可，目前只支持二维图形。
详细参数设定见[AxisInfo](https://github.com/will4906/ChartViewMoudle/wiki/%E5%9D%90%E6%A0%87%E8%BD%B4%E5%8F%82%E6%95%B0(AxisInfo))

用户可以根据以下函数显示或隐藏坐标
* `void enableLeftAxis(boolean bHas);`：左边坐标
* `void enableBottomAxis(boolean bHas);`：底部坐标轴
* `void enableRightAxis(boolean bHas);`：右边坐标轴
* `void enableTopAxis(boolean bHas);`：顶部坐标轴

    