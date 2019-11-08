### 1.Google Play后台会有每个版本及整体的ANR和Crash数据，这个数据需要及时监测。


### 2.Play Console - there's a "Vitals" very important for organic traffic Definitely Safe - Crash 1.09%/ ANR 0.47% / Wake Lock 0.1%，对于一个app的关键字排名和是否被推荐，发布后台的vitals会是一个比较重要的指标。


**Crash 1.09%/ ANR 0.47% / Wake Lock 0.1% 这三个值是一个安全线，比这些指标差的app，会受到负面的影响，从而影响organic traffic。**

![](https://i.pinimg.com/originals/29/e9/80/29e980cd101540633c397a3ba21101e3.png)


1.通过Android Vitals -概览可以看到该数据，每个数据后边会有不良行为阈值，即该项数据的标准线。


2.当发现ANR 和Crash超标时一定要及时同步到项目群里，并艾特开发，确保开发知晓此事。


3.当发现异常时，通过ANR及Crash查看ANR及Crash详情可以发现报告次数较多的log,开发即可通过log的详细内容找出问题所在，解决问题并补发版本。


4.补发版本后要密切注意新版本的ANR及Crash情况，确保数据不再超标后，将数据再次同步到项目群里，以此形成一个闭环。


注意：需注意开发通过友盟也能查看APP的错误数，但有一些错误有时可以通过Google Play 后台监测到，在友盟上却显示不出来，所以发现ANR 和Crash 数据超标时一定要及时告知开发，请他们查找问题并解决问题。 


![](https://i.pinimg.com/originals/12/b8/be/12b8bed139e8e4bbfbd7ca8badb87fc7.png)