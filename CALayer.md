![图](https://github.com/Animenzzzz/Study/blob/master/pic/150628367066332.png)

### CALayer继承NSObj,不能响应事件

* 隐式属性动画的本质是这些属性的变动默认隐含了CABasicAnimation动画实现，详情大家可以参照Xcode帮助文档中“Animatable Properties”一节。
* 在CALayer中很少使用frame属性，因为frame本身不支持动画效果，通常使用bounds和position代替。
* CALayer中透明度使用opacity表示而不是alpha；中心点使用position表示而不是center。
* anchorPoint属性是图层的锚点，范围在（0~1,0~1）表示在x、y轴的比例，这个点永远可以同position（中心点）重合，当图层中心点固定后，调整anchorPoint即可达到调整图层显示位置的作用（因为它永远和position重合）


图层绘图有两种方法，不管使用哪种方法绘制完必须调用图层的setNeedDisplay方法（注意是图层的方法，不是UIView的方法，前面我们介绍过UIView也有此方法）
* 通过图层代理drawLayer: inContext:方法绘制
* 通过自定义图层drawInContext:方法绘制

### Core Animation（包含在Quartz Core框架中）

iOS的核心动画分类：基础动画、关键帧动画、动画组、转场动画

![图](https://github.com/Animenzzzz/Study/blob/master/pic/150628403626215.png)

* CAAnimation：核心动画的基础类，不能直接使用，负责动画运行时间、速度的控制，本身实现了CAMediaTiming协议。
* CAPropertyAnimation：属性动画的基类（通过属性进行动画设置，注意是可动画属性），不能直接使用。
* CAAnimationGroup：动画组，动画组是一种组合模式设计，可以通过动画组来进行所有动画行为的统一控制，组中所有动画效果可以并发执行。
* CATransition：转场动画，主要通过滤镜进行动画效果设置。
* CABasicAnimation：基础动画，通过属性修改进行动画参数控制，只有初始状态和结束状态。
* CAKeyframeAnimation：关键帧动画，同样是通过属性进行动画参数控制，但是同基础动画不同的是它可以有多个状态控制。

基础动画、关键帧动画都属于属性动画，就是通过修改属性值产生动画效果，开发人员只需要设置初始值和结束值，中间的过程动画（又叫“补间动画”）由系统自动计算产生。和基础动画不同的是关键帧动画可以设置多个属性值，每两个属性中间的补间动画由系统自动完成，因此从这个角度而言基础动画又可以看成是有两个关键帧的关键帧动画。

参考：
http://blog.csdn.net/maylorchao/article/details/42652161