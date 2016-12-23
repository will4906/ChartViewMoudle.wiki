此章节主要涵盖了关于背景的绘制

### 背景样式(主要继承了View的方法)
* `setBackgroundColor(int color);`：设置背景色
* `setBackground(Drawable drawable);`： 设置背景图片
* `setBackgroundResource(int resid);`： 设置背景资源

### 背景线(BgLineInfo)
欲添加背景线需要先定义一个BgLineInfo，然后对背景线进行描述

    BgLineInfo bgLineInfo = new BgLineInfo();

