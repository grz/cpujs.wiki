# 初见CPUJS

## 一、为什么会有CPUJS
<br>业界流传一句话：“You can't optimize what you cannot measure”！
<br>没错，监控非常关键，而Web前端一直都缺乏一种可以用来监控页面的CPU开销的方法，由于没有数据的监控和支撑，我们无法衡量我们所做的优化能带来的效应，也无法从监控上去直观地发现产品的CPU开销变化趋势，于是我们急需一种监控手段，而CPUJS一开始就是为了监控Web的CPU开销而生。
<br>而当一个Web页面的功能逻辑越来越复杂，首屏需要执行的任务数就越多。如果我们无法妥善地安排这些任务的调度，它们就会挤在一起执行，导致CPU飙升、页面无法快速响应用户的操作，用户的直接感受就是“卡”。所以CPUJS还有一个关键的功能就是它提供了一个任务调度器可以被用来优化Web页面“卡”的问题。

## 二、CPUJS的功能
<br>其实业界广泛讲到的Web性能优化实际上很多都指的是“展示速度”上的优化，就是如何让首屏内容可以被用户更快的看到；而其实Web性能优化应该还包括另一块，那就是“CPU性能”的优化，就是优化代码执行效率、页面卡的问题。
<br>CPU性能优化这一分支其实大家一直都有在做，《高性能Javascript》等书也不少，但是这些很多都是从微观的角度，就是代码编写质量上去尝试优化性能的。但是仅仅只是微观层面的CPU性能优化是远远不够的，因为一个产品肯定会越做越大，维护的团队肯定会越来越多，模块数量、代码复杂度也是随着时间不断地膨胀。这就肯定会慢慢地导致一个页面打开一下子执行太多的任务，导致CPU飙升、用户感知到卡。
<br>CPUJS最直接的好处就是可以用来捕捉页面CPU开销情况，发现卡的问题，促进CPU性能优化
，它主要包括几大功能：
### 1）监控功能：
监控页面“卡”的情况，实时绘制CPU曲线，方便大家在研发过程中发现卡的地方并优化之。
 ![cpu曲线](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part1.files/image001.png)
在日常开发的时候，可以打开CPUJS的Monitor曲线。这个曲线会实时监控当前页面的运行情况：0%表示任务运行0延时，非常顺畅；100%表示一个任务得延时100ms或以上的时间才会被执行，这就意味着当达到100%的时候，用户的交互会明显感知到卡。
### 2）统计功能：
统计一段时间内“卡”的情况，可以通过不同CPU比率的点来计算这段时间里面卡死的百分比，衡量卡的程度；也可以计算出一段时间内的曲线面积，衡量总运行开销。有了CPUJS的统计功能等于我们可以用CPU性能优化后的数据对比来衡量实际效果。
调用CPUJS.Stat.doCPUStat可以获取一段时间的性能开销统计数据， 将数据上报到统计平台上就可以看出产品日常运行的CPU开销情况了：
 ![开销变化曲线](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part1.files/image003.png)
***
	如果平时有做CPU性能优化，也可以从曲线上看出对比（衡量优化带来的成效）：
 ![优化变化曲线](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part1.files/image005.png)	
***
也可以通过监控发现一些平时日常版本是否对性能造成影响，及时fix：
 ![性能变化曲线](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part1.files/image007.png)
（从监控显示该版本4次放量给CPU性能带来的消耗逐渐增加）
### 3）任务调度功能：
<br>将需要执行的任务都扔给CPUJS的任务调度器，它会根据当前的CPU情况来做智能调度，在尽量不让页面出现“卡”的前提下尽可能快地把任务执行完。
<br>任务调度器可以设置一个阀值，让任务调度执行的过程页面CPU尽量不要超过某个数值，例如下面的例子是我在页面上动态创建10000个图片节点的一个demo：
 ![任务调度器demo](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part1.files/image009.png)
<br>机器越好，任务执行的速度越快，但无论什么样的机器，任务调度器就是要尽量保证任务的调度执行不要导致页面卡死，细水长流式的执行。这种情况非常时候用在一些非首屏展现相关的逻辑处理上。

# Hello CPUJS !!

## 一、	如何获取到CPUJS
<br>Github地址：
<br>https://github.com/grz/cpujs

## 二、	如何使用CPUJS
<br>CPUJS依赖seajs模块加载器：
<pre>
require([' /cpu'],function(cpujs){
	cpujs.bootstrap();//cpujs初始化
	cpujs.load(***);//加载一个任务
	cpujs.fastLoad(***);//快速加载一个任务，享受最高的执行优先级
	cpujs.load(
		[Fn1,fn2,fn3]
);//加载一批任务，并按序执行，不需要单独传参时可以用这种
cpujs.load(fn,arguments);//加载一个任务，并把arguments传给这个函数
});
</pre>
## 三、	如何使用CPUJS来统计页面卡的情况
<pre>
require([' /cpu'],function(cpujs){
	cpujs.bootstrap();//cpujs初始化
	cpujs.Stat.doCPUStat([0,15000],report); //统计从现在开始15秒内的cpu开销情况
});
Function report(dataArray){
	…
}
</pre>
<br>调用cpujs.Stat.doCPUStat接口之后，CPUJS回去采集数据，等到点的时候会把数据整理好回传给回调函数，dataArray包含的数据项如下：
![cpujs统计数据项](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part2.files/image001.jpg)

# 深入理解CPUJS

## 一、CPUJS的原理
<br>由于目前JavaScript并不能直接获取到系统CPU的运行情况（可能以后的浏览器会支持到），所以这里采用延时感知探测原理，直接从用户最直观的感受出发。因为用户之所以会感知到卡就是因为浏览器无法及时响应用户的交互行为，是这个时延太长导致用户感知到卡。
<br>而研究表明，只要交互的延时超过100ms，人类就可以明显感知到卡了。所以CPUJS把这个100ms当成延时的上限来绘制CPU曲线。
为了探测当前页面性能，CPUJS采用每隔100ms定时打时间点的方式，来检测两个点之间的实际时间间隔，假如这个间隔超出了100ms，显示在曲线上就是100%。假如延时大大超出100ms，反映到曲线上会出现一段时间的100%，通过100%持续的长度也可以标识卡的程度。
<br>所以0%表示的是当前页面的交互可以马上被响应、页面流畅、CPU开销低的意思。

## 二、CPUJS的结构图
![cpujs结构图](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part3.files/image001.png)

<br>从结构图可以很清晰的看出CPUJS目前主要包括两大部分：
### 1）Monitor（CPUJS的监控引擎，定时打点，看实际点与点之间的间隔来判断当前卡的程度）
<br>a)Svr（CPUJS模式开启Monitor的按需服务模式，当有服务请求的时候才会运行）
<br>b)Data（Monitor采集到的CPU相关数据的处理模块）
<br>c)UI（UI库整个都是按需异步加载的模块，在需要展示图形化曲线的时候去加载）
<br>d)Stat（Monitor抛给外部的）
### 2）TaskManager（CPU任务调度引擎，目的是通过当前页面整体的CPU开销情况来动态调度任务，避免一次性执行太多任务导致页面卡死而无法马上响应用户的交互行为，导致用户觉得页面很卡）
<br>a)Loader（负责载入任务）
<br>b)Shooter（负责将Loader载入的任务执行掉）
<br>c)GearBox（变速箱，负责增加或减少同时执行的任务数，实现任务的智能调度，确保不卡）
<br>d)Stat（任务执行相关的统计逻辑，例如单次任务执行的开销等）
## 三、CPUJS的配置
### 1)TurnOn 用来打开一些默认不开启的功能：
<br>a)Monitor//是否开启cpu曲线【?cpujs_monitor_on】
<br>b)Stat//是否开启统计功能【?cpujs_stat_on】
<br>c)Log//是否开启log功能【?cpujs_log_on】
<br>d)TryCatch//是否开启任务执行的tryCatch功能，避免任务执行失败影响整体调度【?cpujs_trycatch_on】
<br>e)ConsoleUI//在console里面实时打出的cpu曲线per值，方便查看发生卡的附近执行了哪些函数【?cpujs_consoleui_on】
### 2)TurnOff 用来关掉一些默认开启的功能：
<br>a)TM//是否关闭任务管理器智能调度【?cpujs_tm_off】
<br>b)FastLoad//是否关闭FastLoad【?cpujs_fastload_off】
<br>c)EnergySave//是否关闭节能功能（按需启动Monitor，当没有服务的时候就暂停运转）【?cpujs_energysave_off】
### 3)Config 高级设置选项：
<br>a)TM_MAX_CPU//设置任务调度器尽量不要超过的CPU阀值，默认是30，表示尽量不要让任务执行过程导致Monitor曲线超过30%【CPUJS.Config.TM_MAX_CPU=30;】
<br>b)TM_MISSION_DELAY//设置单次任务执行时间超过多少ms要被log出来，默认是5ms
【CPUJS.Config. TM_MISSION_DELAY =5;】
## 四、CPUJS的配置使用说明
<br>1）一般情况下在页面地址的search里面添加cpujs_debugger，即可以进入cpujs的调试模式，在调试模式下很多默认不开启的功能都会被打开，具体看上面的TurnOn部分
<br>2）TurnOn和TurnOff都可以在页面url里面通过增加参数来设置，具体看上面【】里的解释，多个配置可以用&隔开，例如url?cpujs_monitor_on&cpujs_tm_off
<br>3）TurnOn和TurnOff也可以通过加载完CPUJS之后，通过代码参数赋值来设置，例如：
<pre>
require([' /cpu'],function(cpujs){
	cpujs.TurnOn.Monitor = true; //打开Monitor曲线
	cpujs.TurnOff.TM = true; //关掉任务调度器，每load一个任务，都会马上执行它
cpujs.bootstrap();//先设置好配置再启动cpujs初始化
});
</pre>

# CPUJS的任务调度器

## 一、如何使用任务调度器
<br>任务调度器主要的对外接口有两个，即cpujs.load和cpujs.fastLoad，具体使用如下：
<pre>
require([' /cpu'],function(cpujs){
	cpujs.bootstrap();
	cpujs.load(***);//加载一个任务
	cpujs.fastLoad(***);//快速加载一个任务，享受最高的执行优先级
	cpujs.load(
		[fn1,fn2,fn3]
);//加载一批任务，并按序执行，不需要单独传参时可以用这种
cpujs.load(fn,arguments);//加载一个任务，并把arguments传给这个函数
});
</pre>
<br>可以通过cpujs.Config. TM_MAX_CPU参数来设置任务调度器的阀值，这个阀值是让任务调度器在调度任务执行的过程中确保CPU不要超过的百分比，阀值越大，调度器执行任务速度越快，页面CPU越高，越容易导致用户卡，所以建议这个阀值不要超过50。

## 二、代码需要做什么改造才可以更好地接入任务调度器
<br>为了使用任务调度，程序的代码只需要相应做很少的改动：
<br>1）避免让同步执行的代码分散在各处，而是收归到一个地方，然后用任务调度器按需load进来。
<br>例如将原来到处运行的代码收在一个地方：
![任务调度式写法](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part4.files/image001.png)
<br>然后改为用cpujs.load来加载这些任务：
![任务调度器批量加载任务](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part4.files/image002.png)
<br>这样写的好处是使得整个模块的调度看起来非常清晰，方便维护和进行优化。
<br>2）少用this，或是及时做好保存，因为加载到任务调度器里面的任务是被异步执行的，这点要注意。
<br>3）从大粒度开始加载进任务调度器，如果发现某个任务单次运行开销就有几十ms之多，那就意味着这个任务粒度太大，需要在任务里面将任务分解，再分别加载到任务调度器里面。

## 三、任务调度器的log功能
<br>为了帮助大家更好地控制任务的粒度，在任务调度器里面会统计单次任务执行所需的时间开销，并log出来。
<br>为了让大家自己可以控制粒度，提供了CPUJS.Config. TM_MISSION_DELAY这个配置供大家设置。
<br>这个配置是用来设置单次运行超过多少ms的任务要被log出来，默认是5ms。
<br>例如：
<br>这个表示监控到这个任务当次执行时间为27ms，依此类推。
![任务调度器log](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part4.files/image003.png)
![任务调度器log](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part4.files/image005.png)
![任务调度器log](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part4.files/image006.png)
<br>当知道这些任务单次运行超标，我们就可以有针对性地对其进行优化了。

## 四、使用任务调度器之后对源代码的改造顺序
<br>所以并不是需要每个函数都需要用cpujs.load进来，而是应该自顶向下，先从最大的部分着手，再从log的反馈里进一步分解粒度，以下面这个为例：
<br>一个程序main包含两个模块，m1和m2，改造顺序是这样的：
<pre>
1、先在main里面分别把m1.bootstrap和m2.bootstrap加载进任务调度器
2、从log发现这个两个分别运行时长是10ms和6ms，都大于5ms（这个是默认阀值）
3、先看m1.bootstrap里面的函数，有4个，分别都load到任务调度器里面
4、发现fn3这个函数是7ms，超标，继续深入进去，在把他里面的3个函数再加载到任务调度器里面
5、对m2也是同样的思路进行处理即可
</pre>
![任务调度器改造顺序](https://raw.github.com/grz/cpujs/blog_pages/blog_pages/part4.files/image007.png)
<br>回过头我们可以看到cpujs的任务调度器其实最终这些代码的载入顺序是这样子的（以m1为例）：
<pre>
1、m1.bootstrap()
2、m1.bootstrap->fn1()
3、m1.bootstrap->fn2()
4、m1.bootstrap->fn3()
5、m1.bootstrap->fn3->fn1()
6、m1.bootstrap->fn3->fn2()
7、m1.bootstrap->fn3->fn3()
8、m1.bootstrap->fn4()
</pre>
<br>可见任务调度器是可以保证逻辑运行的顺序的。
<br>至于代码级的JS性能优化，则大家可以参考类似《高性能Javascript》等书籍或是Mozilla的JS引擎工程师David的文章《Know Your Engines: How to Make Your JavaScript Fast》

# CPUJS的其他功能

## cpujs.mark
### 1）cpujs.mark接口说明：
![cpujs.mark接口说明](http://b270.photo.store.qq.com/psb?/V13WOck71v7tkM/.PFe08ouCW8wTuXEy7FevNrNtqmHWKLUjcEMl5NYKwo!/b/dItf8KCBFgAA&bo=twKyAAAAAAABACA!)
### 2）通过cpujs.mark在曲线上打标记，方便定位问题：
![通过cpujs.mark在曲线上打标记，方便定位问题](http://b273.photo.store.qq.com/psb?/V13WOck71v7tkM/kcenbmccPzL2P4oKCHWoWGSqUr6dKcjPpaz7IZl2ymc!/b/dORexqKNFQAA&bo=OAL6AAAAAAABAOc!)
### 3）任务调度器通过cpujs.mark把存在性能问题的函数给标记出来（鼠标移到mark上面可以看到具体的函数内容）：
![任务调度器通过cpujs.mark把存在性能问题的函数给标记出来](http://b270.photo.store.qq.com/psb?/V13WOck71v7tkM/4*SX4HXUvGlAR5cOFK9q50XNR*JF4hIX1qRjEQLO82w!/b/dOTW9KBhGAAA&bo=DQIaAQAAAAABADM!)



书签工具：
javascript:function cpu(){window.CPU_DEBUGGER_TURN_ON=1;var d=document,b=d.body;try{if(!b)throw(0);d.title="【QZONE CPU】";if(typeof(QZFL)=="undefined"){var s1=d.createElement("scr"+"ipt");s1.setAttribute("src","http://qzs.qq.com/ac/qzone/qzfl/qzfl_2.1.1.4.js");b.appendChild(s1);}if(typeof(QZONE)=="undefined"||typeof(QZONE.CPU)=="undefined"){var s2=d.createElement("scr"+"ipt");s2.setAttribute("src","http://qzs.qq.com/qzone/v6/engine/cpu/cpu.js?grz="+Math.random());b.appendChild(s2);window.CPU_DEBUGGER_PAUSE=0;}else{window.CPU_DEBUGGER_PAUSE=!window.CPU_DEBUGGER_PAUSE;}}catch(e){alert(e);}}cpu();void(0)