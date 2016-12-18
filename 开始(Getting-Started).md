此章节主要涵盖了使用这个库的基本设置

### 添加依赖关系(Add dependency）

编译后将aar导入进工程中，具体导入方法见我的博客--[Android Studio生成aar并导入使用](http://blog.csdn.net/will4906/article/details/53216531)

### 创建view

使用线性图表，将他添加进xml文件中


     <com.example.will.chartviewlib.LineChartView
        android:id="@+id/line_chart_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content" />


然后从你的activity，fragment或者其他什么中获取这个控件

    LineChartView lineChartView = (LineChartView)findViewById(R.id.line_chart_view);

或者从你的java代码代码中创建他，然后添加到ui布局中

    LineChartView lineChartView = new LineChartView(context);

    RelativeLayout rl = (RelativeLayout) findViewById(R.id.relativeLayout);

    rl.add(lineChartView);

