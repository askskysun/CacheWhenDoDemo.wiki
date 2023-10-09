<html>
<body>
<!--StartFragment--><h3 id="项目地址" class="atx">项目地址</h3>
<p>github：<a href="https://github.com/askskysun/CacheWhenDoDemo">CacheWhenDoDemo</a></p>
<p>gitee：<a href="https://gitee.com/DragonStream/CacheWhenDoDemo">CacheWhenDoDemo: 缓存定时处理工具类</a></p>
<h3 id="针对需求：" class="atx">针对需求：</h3>
<p>频繁处理事件，但是不需要每次都执行，只要定时处理最新数据操作，适用如列表刷新前的处理场景。</p>
<h3 id="本工具类的性能优化：" class="atx">本工具类的性能优化：</h3>
<p>用多线程处理事件，提升性能；</p>
<p>防止内存泄漏</p>
<h3 id="数据安全性：" class="atx">数据安全性：</h3>
<p>使用数据操作进行克隆，防止更改原数据；</p>
<p>使用锁机制，线程安全</p>
<h3 id="灵活配置：" class="atx">灵活配置：</h3>
<p>可以定位调用位置，在回调时方便区分每个调用位置的不同处理；</p>
<p>执行线程数；</p>
<p>缓存定时时间；</p>
<p>执行操作是否需要等待上一个执行完成；</p>
<p>停止是否中断当前执行线程；</p>
<h3 id="2种实现方式" class="atx">2种实现方式</h3>
<h4 id="一、使用线程池实现" class="atx">一、使用线程池实现</h4>
<p>使用步骤：</p>
<h6 id="公共类使用" class="atx">公共类使用</h6>
<p>1、进行配置和构造</p>
<pre><code class="fenced-code-block language-java">        cacheWhenDoHelper = CommonCacheWhenDoHelper.getInstance()
                //是否进行调试
                .setDebug(true)
                //设置 owner 防止内存泄漏
                .setLifecycleOwner(this)
                //延迟启动时间
                .setInitialDelay(3)
                //循环执行是否等待上一个执行完毕
                .setAtFixed(true)
                //执行线程数
                .setThreadCount(2)
                //循环时间
                .setPeriod(5)
                //单位
                .setUnit(TimeUnit.SECONDS)
                // 停止方式,正在执行的任务会继续执行下去，没有被执行的则中断
                .setShutdown(false)
                //设置处理线程 为null则为当前线程
                .setScheduler(null)
                //操作事件的处理接口
                .setDoOperationInterface(new CommonDoOperationInterface() {
                    @Override
                    public void doOperation(BaseParameterCacheBean cloneData, List&lt;String&gt; eventIdList) {
                        Log.i(TAG, &quot;每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper1  doOperation 回调  eventData：&quot;
                                + JsonUtils.javabeanToJson(cloneData)
                                + &quot;\n eventIdList:&quot; + JsonUtils.javabeanToJson(eventIdList));
                        Log.i(TAG, &quot;cacheWhenDoHelper1 回调线程  ：&quot; + Thread.currentThread());

                        //此处模拟一个耗时操作


                        ParameterCacheMy data1 = (ParameterCacheMy) cloneData;
                        List&lt;String&gt; dataList = data1.getData();
                        for (int i = 0; i &lt; dataList.size(); i++) {
                            dataList.set(i, &quot;操作结果:第&quot; + i + &quot;个，事件id为：&quot; + dataList.get(i));
                        }
                        Log.i(TAG, &quot;每一秒钟执行 处理完成 cacheWhenDoHelper1  doOperation 回调 ：eventIdList:&quot; + JsonUtils.javabeanToJson(eventIdList)
                                + &quot;\n 结果:&quot; + JsonUtils.javabeanToJson(dataList));
                        for (int i = 0; i &lt; eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, &quot;去做 &quot; + eventId + &quot;之后的事情&quot;);
                        }
                    }
                })
                .build();</code></pre>
<p>2、重写数据缓存类，用于储存操作的数据，需要实现克隆方法</p>
<pre><code class="fenced-code-block language-java">    /**
     * 重写缓存类
     * 保存操作的数据作为属性，可以自由包装
     */
    private static class ParameterCacheMy extends BaseParameterCacheBean {
        public List&lt;String&gt; getData() {
            return dataList;
        }

        public void setData(List&lt;String&gt; dataList) {
            this.dataList = dataList;
        }

        private List&lt;String&gt; dataList;

        public ParameterCacheMy() {
        }

        /**
         * 此类一定要实现  复制一份数据，不影响原数据
         *
         * @return
         */
        @Override
        public ParameterCacheMy clone() {
            ParameterCacheMy parameterCacheMy = new ParameterCacheMy();
            List&lt;String&gt; dataListClone = new ArrayList&lt;&gt;();
            dataListClone.addAll(dataList);
            parameterCacheMy.setData(dataListClone);
            return parameterCacheMy;
        }
    }</code></pre>
<p>3、执行操作</p>
<pre><code class="fenced-code-block language-java">    private void do1(CommonCacheWhenDoHelper cacheWhenDoHelper) {
        Log.i(TAG, &quot;do1&quot;);
        /**
         * 执行操作
         * 一个CacheWhenDoHelper对象只能传一种 参数类型
         * @param idEvent   操作事件的id，记录执行操作的位置，操作回调会返回此id
         * @param onCreateParameterCache   操作处理的参数 / 创建缓存数据，作为结果返回
         */
        cacheWhenDoHelper.doCacheWhen(&quot;do1&quot;, new OnCreateParameterCache() {
            @Override
            public BaseParameterCacheBean onCreateParameterCache() {
                ParameterCacheMy parameterCacheMy = new ParameterCacheMy();
                List&lt;String&gt; arrayList = new ArrayList();
                for (int i = 0; i &lt; 6; i++) {
                    arrayList.add(&quot;1&quot;);
                }
                parameterCacheMy.setData(arrayList);
                Log.i(TAG, &quot;do1 传入数据 parameterCacheMy：&quot; + JsonUtils.javabeanToJson(parameterCacheMy));
                return parameterCacheMy;
            }
        });
    }</code></pre>
<p>4、需要停止时调用</p>
<pre><code class="fenced-code-block language-java"> cacheWhenDoHelper.stop();</code></pre>
<p>其中需要注意如果不设置setDoOperationInterface()，会默认发送eventbus。</p>
<p>即以上1步骤改为</p>
<p>1、进行配置和构造</p>
<pre><code class="fenced-code-block language-java">              cacheWhenDoHelper = CommonCacheWhenDoHelper.getInstance()
                //是否进行调试
                .setDebug(true)
                //设置 owner 防止内存泄漏
                .setLifecycleOwner(this)
                //延迟启动时间
                .setInitialDelay(3)
                //循环执行是否等待上一个执行完毕
                .setAtFixed(true)
                //执行线程数
                .setThreadCount(2)
                //循环时间
                .setPeriod(5)
                //单位
                .setUnit(TimeUnit.SECONDS)
                // 停止方式,正在执行的任务会继续执行下去，没有被执行的则中断
                .setShutdown(false)
                //设置处理线程 为null则为当前线程
                .setScheduler(null)
                .build();</code></pre>
<p>2、操作方法的实现，注意此处在子线程执行</p>
<pre><code class="fenced-code-block language-java">       LiveEventBus.get(CacheWhenContants.EventbusContants.COMMONCACHEWHENDO_EVENT, CommonEventDataBean.class)
                .observe(this, new Observer&lt;CommonEventDataBean&gt;() {
                    @Override
                    public void onChanged(CommonEventDataBean eventDataBean) {
                        ParameterCacheMy cloneData = (ParameterCacheMy) eventDataBean.getCacheBeanClone();
                        Log.i(TAG, &quot;每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper2  doOperation 回调  eventData：&quot;
                                + JsonUtils.javabeanToJson(eventDataBean));
                        //此处模拟一个耗时操作
                        long count = 0;
                        for (int i = 0; i &lt; 100000; i++) {
                            count += i + i + i;
                        }

                        for (int i = 0; i &lt; 100000; i++) {
                            count += (i + i + i) * 3 - i;
                        }
                        Log.d(&quot;TAG&quot;, &quot;doOperation: &quot; + count);

                        List&lt;String&gt; dataList = cloneData.getData();
                        List&lt;String&gt; eventIdList = eventDataBean.getIdList();
                        for (int i = 0; i &lt; dataList.size(); i++) {
                            dataList.set(i, &quot;第&quot; + i + &quot;个结果:&quot; + dataList.get(i));
                        }
                        Log.i(TAG, &quot;每一秒钟执行 处理完成 cacheWhenDoHelper2  doOperation 回调 ：eventIdList:&quot; + JsonUtils.javabeanToJson(eventIdList)
                                + &quot;\n 结果:&quot; + JsonUtils.javabeanToJson(dataList));

                        for (int i = 0; i &lt; eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, &quot;去做 &quot; + eventId + &quot;之后的事情&quot;);
                        }
                    }
                });</code></pre>
<h6 id="简单类使用" class="atx">简单类使用</h6>
<p>SimpleCacheWhenDaHelper类传入参数无须实现BaseParameterCacheBean，可以直接传入传入除了char以外的基础数据类型和String类型。</p>
<p><strong>注意：如果传入非指定类型会报异常。</strong></p>
<p>使用示例：</p>
<p>1、进行配置和构造</p>
<pre><code class="fenced-code-block language-java">       SimpleCacheWhenDaHelper&lt;String&gt; cacheWhenDoHelper = SimpleCacheWhenDaHelper.getInstance()
                //是否进行调试
                .setDebug(true)
                .setAtFixed(false)
                .setThreadCount(9)
                .setPeriod(200)
                .setShutdown(true)
                .setUnit(TimeUnit.MILLISECONDS)
                .setScheduler(Schedulers.io())
                //操作事件的处理接口
                .setDoOperationInterface(new SimpleDoOperationInterface&lt;String&gt;() {
                    @Override
                    public void doOperation(String cloneData, List&lt;String&gt; eventIdList) {
                        Log.i(TAG, &quot;每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper3  doOperation 回调  cloneData：&quot;
                                + JsonUtils.javabeanToJson(cloneData));
                        Log.i(TAG, &quot;cacheWhenDoHelper3 回调线程  ：&quot; + Thread.currentThread());
                        if (cloneData == null) {
                            return;
                        }

                        //此处模拟一个耗时操作
                        int imax = 0;
                        int jmax = 0;
                        for (int i = 0; i &lt; 100000; i++) {
                            for (int j = 0; j &lt; 100; j++) {
                                jmax = j;
                            }
                            imax = i;
                        }

                        Log.i(TAG, &quot;每一秒钟执行 处理完成 cacheWhenDoHelper3  doOperation 回调 ：eventIdList:&quot; + JsonUtils.javabeanToJson(eventIdList)
                                + &quot;\n 结果:&quot; + cloneData + imax + jmax);

                        for (int i = 0; i &lt; eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, &quot;去做 &quot; + eventId + &quot;之后的事情&quot;);
                        }
                    }
                })
                .build();</code></pre>
<p>2、执行操作</p>
<pre><code class="fenced-code-block language-java">        /**
         * 执行操作
         * 一个CacheWhenDoHelper对象只能传一种 参数类型
         * @param idEvent   操作事件的id，记录执行操作的位置，操作回调会返回此id
         * @param t  创建缓存数据，作为结果返回
         */
cacheWhenDoHelper.doCacheWhen(&quot;do3&quot;, &quot;传入类型为String的值&quot;);</code></pre>
<p>使用EventBus的方式处理操作，如果没有在方法setDoOperationInterface()中传入实例，会默认发送eventbus。</p>
<pre><code class="fenced-code-block language-java">        LiveEventBus.get(CacheWhenContants.EventbusContants.SIMPLECACHEWHENDO_EVENT, SimpleEventDataBean.class)
                .observe(this, new Observer&lt;SimpleEventDataBean&gt;() {
                    @Override
                    public void onChanged(SimpleEventDataBean eventDataBean) {
                      String aString = (String) eventDataBean.getData();
                        Log.i(TAG, &quot;每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper4  doOperation 回调  eventData：&quot;
                                + JsonUtils.javabeanToJson(eventDataBean));
                        //此处模拟一个耗时操作
                        long count = 0;
                        for (int i = 0; i &lt; 100000; i++) {
                            count += i + i + i;
                        }

                        for (int i = 0; i &lt; 100000; i++) {
                            count += (i + i + i) * 3 - i;
                        }
                        Log.d(&quot;TAG&quot;, &quot;doOperation: &quot; + count);

                        List&lt;String&gt; eventIdList = eventDataBean.getIdList();
                        Log.i(TAG, &quot;每一秒钟执行 处理完成 cacheWhenDoHelper4  doOperation 回调 ：eventIdList:&quot; + JsonUtils.javabeanToJson(eventIdList)
                                + &quot;\n 结果:&quot; + aString + &quot; count:&quot;+ count);

                        for (int i = 0; i &lt; eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, &quot;去做 &quot; + eventId + &quot;之后的事情&quot;);
                        }
                    }
                });</code></pre>
<h6 id="eventbus对应关系为" class="atx">EventBus对应关系为</h6>


工具类 | eventbus的key | eventbus的value
-- | -- | --
SimpleCacheWhenDaHelper | CacheWhenContants.EventbusContants.SIMPLECACHEWHENDO_EVENT | SimpleEventDataBean
CommonCacheWhenDoHelper | CacheWhenContants.EventbusContants.COMMONCACHEWHENDO_EVENT | CommonEventDataBean


<h4 id="二、使用rxjava实现" class="atx">二、使用rxjava实现</h4>
<p>使用步骤</p>
<p>1、初始化配置和实现操作方法，在OnWhenDoCallBack中实现操作方法；</p>
<pre><code class="fenced-code-block language-java">        rxCacheWhenDoHelper = RxCacheWhenDoHelper.getInstance()
                //是否打开调试日志
                .setDebug(true)
                //设置 owner 防止内存泄漏
                .setLifecycleOwner(this)
                //设置时间单位
                .setUnit(TimeUnit.SECONDS)
                //设置缓存时间
                .setPeriod(5)
                //设置处理线程  默认是当前线程
                .setScheduler(AndroidSchedulers.mainThread())
                //操作事件的处理接口
                .setWhenDoCallBack(new OnWhenDoCallBack() {
                    @Override
                    public void onNext(@NonNull RxCacheWhenDoDataBean rxCacheWhenDoDataBean) {
                        Log.i(TAG, &quot;获得处理数据: &quot; + JsonUtils.javabeanToJson(rxCacheWhenDoDataBean));

                        List&lt;String&gt; eventIdList = rxCacheWhenDoDataBean.getEventIdList();
                        if (eventIdList != null) {
                            for (int i = 0; i &lt; eventIdList.size(); i++) {
                                String eventId = eventIdList.get(i);
                                Log.i(TAG, &quot;处理: &quot; + eventId + &quot; 之后的事&quot;);
                            }
                        }
                    }

                    @Override
                    public void onError(@NonNull Throwable throwable) {
                        Log.e(TAG, &quot;WhenDoCallBack throwable: &quot; + throwable.toString());
                    }
                })
                .builder();</code></pre>
<p>2、调用操作</p>
<pre><code class="fenced-code-block language-java">  rxCacheWhenDoHelper.doCacheWhen(&quot;buttonId1&quot;, &quot;参数：button1&quot;);</code></pre>
<p>3、需要停止时调用</p>
<pre><code class="fenced-code-block language-java"> rxCacheWhenDoHelper.stop();</code></pre>
<h3 id="打成jar包使用" class="atx">打成jar包使用</h3>
<p>项目中已经配置好，可以直接生成jar包使用。</p>
<p>1、打开library目录下的build.gradle文件，更改jar包版本号；</p>
<p>2、在AndroidStudio-&gt;Terminal中输入命令并回车：</p>
<pre><code class="fenced-code-block language-java">gradlew makeJar</code></pre>
<p>3、如果是在公用的library中依赖jar包，为确保其他module中能使用，还需要添加依赖</p>
<p><strong>线程池方式实现</strong></p>
<pre><code class="fenced-code-block language-java">    api &#39;com.google.code.gson:gson:2.8.5&#39;
    //viewModel和liveData
    api &#39;androidx.lifecycle:lifecycle-extensions:2.0.0&#39;
    //基于LiveData的事件总线，能避免不及时解除观察导致内存泄漏，可跨进程，缺点：无法移除事件，不适用于组件间事件/数据传递 详情查看 EventBusHelper 对比三种事件总线
    //https://github.com/JeremyLiao/LiveEventBus   详解：https://blog.csdn.net/augfun/article/details/109960387
    api &#39;io.github.jeremyliao:live-event-bus-x:1.8.0&#39;
    // RxJava
    api &quot;io.reactivex.rxjava3:rxjava:3.1.6&quot;</code></pre>
<p><strong>rxjava实现</strong></p>
<pre><code class="fenced-code-block language-java">   // RxJava
    api &quot;io.reactivex.rxjava3:rxjava:3.1.6&quot;
    // AutoDispose 2.x https://uber.github.io/AutoDispose/
    api &#39;com.uber.autodispose2:autodispose-android:2.0.0&#39;
    api &#39;com.uber.autodispose2:autodispose-androidx-lifecycle:2.0.0&#39;</code></pre>
<h3 id="使用grade依赖" class="atx">使用grade依赖</h3>
<p>1、工程的<code>build.gralde</code> 的<code>buildscript</code>和<code>allprojects</code>新建</p>
<pre><code class="fenced-code-block language-java">repositories {  
    mavenCentral()  
    maven { url &#39;https://jitpack.io&#39; }  
}</code></pre>
<p>2、<code>module</code> 的 <code>build.gradle</code> 中添加</p>
<pre><code class="fenced-code-block language-java">dependencies {
    implementation &#39;com.gitee.DragonStream:CacheWhenDoDemo:v1.0&#39;
}</code></pre>
<!--EndFragment-->
</body>
</html>### 项目地址

github：[[CacheWhenDoDemo](https://github.com/askskysun/CacheWhenDoDemo)](https://github.com/askskysun/CacheWhenDoDemo)

gitee：[[CacheWhenDoDemo: 缓存定时处理工具类](https://gitee.com/DragonStream/CacheWhenDoDemo)](https://gitee.com/DragonStream/CacheWhenDoDemo)

### 针对需求：

频繁处理事件，但是不需要每次都执行，只要定时处理最新数据操作，适用如列表刷新前的处理场景。

### 本工具类的性能优化：

用多线程处理事件，提升性能；

防止内存泄漏

### 数据安全性：

使用数据操作进行克隆，防止更改原数据；

使用锁机制，线程安全

### 灵活配置：

可以定位调用位置，在回调时方便区分每个调用位置的不同处理；

执行线程数；

缓存定时时间；

执行操作是否需要等待上一个执行完成；

停止是否中断当前执行线程；

### 2种实现方式

#### 一、使用线程池实现

使用步骤：

###### 公共类使用

1、进行配置和构造

```java
        cacheWhenDoHelper = CommonCacheWhenDoHelper.getInstance()
                //是否进行调试
                .setDebug(true)
                //设置 owner 防止内存泄漏
                .setLifecycleOwner(this)
                //延迟启动时间
                .setInitialDelay(3)
                //循环执行是否等待上一个执行完毕
                .setAtFixed(true)
                //执行线程数
                .setThreadCount(2)
                //循环时间
                .setPeriod(5)
                //单位
                .setUnit(TimeUnit.SECONDS)
                // 停止方式,正在执行的任务会继续执行下去，没有被执行的则中断
                .setShutdown(false)
                //设置处理线程 为null则为当前线程
                .setScheduler(null)
                //操作事件的处理接口
                .setDoOperationInterface(new CommonDoOperationInterface() {
                    @Override
                    public void doOperation(BaseParameterCacheBean cloneData, List<String> eventIdList) {
                        Log.i(TAG, "每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper1  doOperation 回调  eventData："
                                + JsonUtils.javabeanToJson(cloneData)
                                + "\n eventIdList:" + JsonUtils.javabeanToJson(eventIdList));
                        Log.i(TAG, "cacheWhenDoHelper1 回调线程  ：" + Thread.currentThread());

                        //此处模拟一个耗时操作


                        ParameterCacheMy data1 = (ParameterCacheMy) cloneData;
                        List<String> dataList = data1.getData();
                        for (int i = 0; i < dataList.size(); i++) {
                            dataList.set(i, "操作结果:第" + i + "个，事件id为：" + dataList.get(i));
                        }
                        Log.i(TAG, "每一秒钟执行 处理完成 cacheWhenDoHelper1  doOperation 回调 ：eventIdList:" + JsonUtils.javabeanToJson(eventIdList)
                                + "\n 结果:" + JsonUtils.javabeanToJson(dataList));
                        for (int i = 0; i < eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, "去做 " + eventId + "之后的事情");
                        }
                    }
                })
                .build();
```

2、重写数据缓存类，用于储存操作的数据，需要实现克隆方法

```java
    /**
     * 重写缓存类
     * 保存操作的数据作为属性，可以自由包装
     */
    private static class ParameterCacheMy extends BaseParameterCacheBean {
        public List<String> getData() {
            return dataList;
        }

        public void setData(List<String> dataList) {
            this.dataList = dataList;
        }

        private List<String> dataList;

        public ParameterCacheMy() {
        }

        /**
         * 此类一定要实现  复制一份数据，不影响原数据
         *
         * @return
         */
        @Override
        public ParameterCacheMy clone() {
            ParameterCacheMy parameterCacheMy = new ParameterCacheMy();
            List<String> dataListClone = new ArrayList<>();
            dataListClone.addAll(dataList);
            parameterCacheMy.setData(dataListClone);
            return parameterCacheMy;
        }
    }
```

3、执行操作

```java
    private void do1(CommonCacheWhenDoHelper cacheWhenDoHelper) {
        Log.i(TAG, "do1");
        /**
         * 执行操作
         * 一个CacheWhenDoHelper对象只能传一种 参数类型
         * @param idEvent   操作事件的id，记录执行操作的位置，操作回调会返回此id
         * @param onCreateParameterCache   操作处理的参数 / 创建缓存数据，作为结果返回
         */
        cacheWhenDoHelper.doCacheWhen("do1", new OnCreateParameterCache() {
            @Override
            public BaseParameterCacheBean onCreateParameterCache() {
                ParameterCacheMy parameterCacheMy = new ParameterCacheMy();
                List<String> arrayList = new ArrayList();
                for (int i = 0; i < 6; i++) {
                    arrayList.add("1");
                }
                parameterCacheMy.setData(arrayList);
                Log.i(TAG, "do1 传入数据 parameterCacheMy：" + JsonUtils.javabeanToJson(parameterCacheMy));
                return parameterCacheMy;
            }
        });
    }
```

4、需要停止时调用

```java
 cacheWhenDoHelper.stop();
```

其中需要注意如果不设置setDoOperationInterface()，会默认发送eventbus。

即以上1步骤改为

1、进行配置和构造

```java
              cacheWhenDoHelper = CommonCacheWhenDoHelper.getInstance()
                //是否进行调试
                .setDebug(true)
                //设置 owner 防止内存泄漏
                .setLifecycleOwner(this)
                //延迟启动时间
                .setInitialDelay(3)
                //循环执行是否等待上一个执行完毕
                .setAtFixed(true)
                //执行线程数
                .setThreadCount(2)
                //循环时间
                .setPeriod(5)
                //单位
                .setUnit(TimeUnit.SECONDS)
                // 停止方式,正在执行的任务会继续执行下去，没有被执行的则中断
                .setShutdown(false)
                //设置处理线程 为null则为当前线程
                .setScheduler(null)
                .build();
```

2、操作方法的实现，注意此处在子线程执行

```java
       LiveEventBus.get(CacheWhenContants.EventbusContants.COMMONCACHEWHENDO_EVENT, CommonEventDataBean.class)
                .observe(this, new Observer<CommonEventDataBean>() {
                    @Override
                    public void onChanged(CommonEventDataBean eventDataBean) {
                        ParameterCacheMy cloneData = (ParameterCacheMy) eventDataBean.getCacheBeanClone();
                        Log.i(TAG, "每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper2  doOperation 回调  eventData："
                                + JsonUtils.javabeanToJson(eventDataBean));
                        //此处模拟一个耗时操作
                        long count = 0;
                        for (int i = 0; i < 100000; i++) {
                            count += i + i + i;
                        }

                        for (int i = 0; i < 100000; i++) {
                            count += (i + i + i) * 3 - i;
                        }
                        Log.d("TAG", "doOperation: " + count);

                        List<String> dataList = cloneData.getData();
                        List<String> eventIdList = eventDataBean.getIdList();
                        for (int i = 0; i < dataList.size(); i++) {
                            dataList.set(i, "第" + i + "个结果:" + dataList.get(i));
                        }
                        Log.i(TAG, "每一秒钟执行 处理完成 cacheWhenDoHelper2  doOperation 回调 ：eventIdList:" + JsonUtils.javabeanToJson(eventIdList)
                                + "\n 结果:" + JsonUtils.javabeanToJson(dataList));

                        for (int i = 0; i < eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, "去做 " + eventId + "之后的事情");
                        }
                    }
                });
```

###### 简单类使用

SimpleCacheWhenDaHelper类传入参数无须实现BaseParameterCacheBean，可以直接传入传入除了char以外的基础数据类型和String类型。

**注意：如果传入非指定类型会报异常。**

使用示例：

1、进行配置和构造

```java
       SimpleCacheWhenDaHelper<String> cacheWhenDoHelper = SimpleCacheWhenDaHelper.getInstance()
                //是否进行调试
                .setDebug(true)
                .setAtFixed(false)
                .setThreadCount(9)
                .setPeriod(200)
                .setShutdown(true)
                .setUnit(TimeUnit.MILLISECONDS)
                .setScheduler(Schedulers.io())
                //操作事件的处理接口
                .setDoOperationInterface(new SimpleDoOperationInterface<String>() {
                    @Override
                    public void doOperation(String cloneData, List<String> eventIdList) {
                        Log.i(TAG, "每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper3  doOperation 回调  cloneData："
                                + JsonUtils.javabeanToJson(cloneData));
                        Log.i(TAG, "cacheWhenDoHelper3 回调线程  ：" + Thread.currentThread());
                        if (cloneData == null) {
                            return;
                        }

                        //此处模拟一个耗时操作
                        int imax = 0;
                        int jmax = 0;
                        for (int i = 0; i < 100000; i++) {
                            for (int j = 0; j < 100; j++) {
                                jmax = j;
                            }
                            imax = i;
                        }

                        Log.i(TAG, "每一秒钟执行 处理完成 cacheWhenDoHelper3  doOperation 回调 ：eventIdList:" + JsonUtils.javabeanToJson(eventIdList)
                                + "\n 结果:" + cloneData + imax + jmax);

                        for (int i = 0; i < eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, "去做 " + eventId + "之后的事情");
                        }
                    }
                })
                .build();
```

2、执行操作

```java
        /**
         * 执行操作
         * 一个CacheWhenDoHelper对象只能传一种 参数类型
         * @param idEvent   操作事件的id，记录执行操作的位置，操作回调会返回此id
         * @param t  创建缓存数据，作为结果返回
         */
cacheWhenDoHelper.doCacheWhen("do3", "传入类型为String的值");
```

使用EventBus的方式处理操作，如果没有在方法setDoOperationInterface()中传入实例，会默认发送eventbus。

```java
        LiveEventBus.get(CacheWhenContants.EventbusContants.SIMPLECACHEWHENDO_EVENT, SimpleEventDataBean.class)
                .observe(this, new Observer<SimpleEventDataBean>() {
                    @Override
                    public void onChanged(SimpleEventDataBean eventDataBean) {
                      String aString = (String) eventDataBean.getData();
                        Log.i(TAG, "每一秒钟执行 拿到缓存数据，开始执行操作  cacheWhenDoHelper4  doOperation 回调  eventData："
                                + JsonUtils.javabeanToJson(eventDataBean));
                        //此处模拟一个耗时操作
                        long count = 0;
                        for (int i = 0; i < 100000; i++) {
                            count += i + i + i;
                        }

                        for (int i = 0; i < 100000; i++) {
                            count += (i + i + i) * 3 - i;
                        }
                        Log.d("TAG", "doOperation: " + count);

                        List<String> eventIdList = eventDataBean.getIdList();
                        Log.i(TAG, "每一秒钟执行 处理完成 cacheWhenDoHelper4  doOperation 回调 ：eventIdList:" + JsonUtils.javabeanToJson(eventIdList)
                                + "\n 结果:" + aString + " count:"+ count);

                        for (int i = 0; i < eventIdList.size(); i++) {
                            String eventId = eventIdList.get(i);
                            Log.i(TAG, "去做 " + eventId + "之后的事情");
                        }
                    }
                });
```

###### EventBus对应关系为

| 工具类 | eventbus的key | eventbus的value |
| --- | --- | --- |
| SimpleCacheWhenDaHelper | CacheWhenContants.EventbusContants.SIMPLECACHEWHENDO_EVENT | SimpleEventDataBean |
| CommonCacheWhenDoHelper | CacheWhenContants.EventbusContants.COMMONCACHEWHENDO_EVENT | CommonEventDataBean |

#### 二、使用rxjava实现

使用步骤

1、初始化配置和实现操作方法，在OnWhenDoCallBack中实现操作方法；

```java
        rxCacheWhenDoHelper = RxCacheWhenDoHelper.getInstance()
                //是否打开调试日志
                .setDebug(true)
                //设置 owner 防止内存泄漏
                .setLifecycleOwner(this)
                //设置时间单位
                .setUnit(TimeUnit.SECONDS)
                //设置缓存时间
                .setPeriod(5)
                //设置处理线程  默认是当前线程
                .setScheduler(AndroidSchedulers.mainThread())
                //操作事件的处理接口
                .setWhenDoCallBack(new OnWhenDoCallBack() {
                    @Override
                    public void onNext(@NonNull RxCacheWhenDoDataBean rxCacheWhenDoDataBean) {
                        Log.i(TAG, "获得处理数据: " + JsonUtils.javabeanToJson(rxCacheWhenDoDataBean));

                        List<String> eventIdList = rxCacheWhenDoDataBean.getEventIdList();
                        if (eventIdList != null) {
                            for (int i = 0; i < eventIdList.size(); i++) {
                                String eventId = eventIdList.get(i);
                                Log.i(TAG, "处理: " + eventId + " 之后的事");
                            }
                        }
                    }

                    @Override
                    public void onError(@NonNull Throwable throwable) {
                        Log.e(TAG, "WhenDoCallBack throwable: " + throwable.toString());
                    }
                })
                .builder();
```

2、调用操作

```java
  rxCacheWhenDoHelper.doCacheWhen("buttonId1", "参数：button1");
```

3、需要停止时调用

```java
 rxCacheWhenDoHelper.stop();
```

### 打成jar包使用

项目中已经配置好，可以直接生成jar包使用。

1、打开library目录下的build.gradle文件，更改jar包版本号；

2、在AndroidStudio->Terminal中输入命令并回车：

```java
gradlew makeJar
```

3、如果是在公用的library中依赖jar包，为确保其他module中能使用，还需要添加依赖

**线程池方式实现**

```java
    api 'com.google.code.gson:gson:2.8.5'
    //viewModel和liveData
    api 'androidx.lifecycle:lifecycle-extensions:2.0.0'
    //基于LiveData的事件总线，能避免不及时解除观察导致内存泄漏，可跨进程，缺点：无法移除事件，不适用于组件间事件/数据传递 详情查看 EventBusHelper 对比三种事件总线
    //https://github.com/JeremyLiao/LiveEventBus   详解：https://blog.csdn.net/augfun/article/details/109960387
    api 'io.github.jeremyliao:live-event-bus-x:1.8.0'
    // RxJava
    api "io.reactivex.rxjava3:rxjava:3.1.6"
```

**rxjava实现**

```java
   // RxJava
    api "io.reactivex.rxjava3:rxjava:3.1.6"
    // AutoDispose 2.x https://uber.github.io/AutoDispose/
    api 'com.uber.autodispose2:autodispose-android:2.0.0'
    api 'com.uber.autodispose2:autodispose-androidx-lifecycle:2.0.0'
```

### 使用grade依赖

1、工程的`build.gralde` 的`buildscript`和`allprojects`新建

```java
repositories {  
    mavenCentral()  
    maven { url 'https://jitpack.io' }  
}
```

2、`module` 的 `build.gradle` 中添加

```java
dependencies {
    implementation 'com.gitee.DragonStream:CacheWhenDoDemo:v1.0'
}
```