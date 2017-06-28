### GSYBaseVideoPlayer 

　抽象类，底层接口、全屏与小窗口效果逻辑处理类。

　全屏和小窗口效果，都是切换了一个新的播放器用于展示，所以如果需要实现一些自定义效果，在继承播放器后，需要在继承的播放器中重载```startWindowFullscreen```方法，通过```super.startWindowFullscreen```获取到全屏播放器，对其做同样的设置(自定义UI，自定义回调，逻辑等)，详细可参考StandardGSYVideoPlayer的```startWindowFullscreen```。


**1、全屏接口**

```
/**
  * 播放全屏效果
  *
  * @param context
  * @param actionBar 是否有actionBar，有的话需要隐藏
  * @param statusBar 是否有状态bar，有的话需要隐藏
  * 此处返回了全屏的播放器
  */
 public GSYBaseVideoPlayer startWindowFullscreen(final Context context, final boolean actionBar, final boolean statusBar)
```

**2、退出全屏**

```
/**
  * 退出全屏效果
  */
 public void clearFullscreenLayout()

```

另外StandardGSYVideoPlayer还有静态方法
```
/**
 * 退出全屏，主要用于返回键
 *
 * @return 返回是否全屏
 */
public static boolean backFromWindowFull(Context context) 
```

**3、视频显示可拖动小窗口**

```
 /**
  * 显示小窗口
  *
  * @param size 小窗口大小
  * @param actionBar 是否有actionBar，有的话需要隐藏
  * @param statusBar 是否有状态bar，有的话需要隐藏
  */
 public GSYBaseVideoPlayer showSmallVideo(Point size, final boolean actionBar, final boolean statusBar)


```

**4、视频显小窗口返回**

```

 /**
  * 隐藏小窗口
  */
 public void hideSmallVideo() 

```

**5、当前是否全屏**

```

 public boolean isIfCurrentIsFullscreen() {
     return mIfCurrentIsFullscreen;
 }

```

**6、是否需要使用全屏动画**

```
 /**
  * 全屏动画
  *
  * @param showFullAnimation 是否使用全屏动画效果
  */
 public void setShowFullAnimation(boolean showFullAnimation)
```

**7、是否循环播放**

```
 /**
  * 设置循环
  */
 public void setLooping(boolean looping)

```

**8、是否开启自动旋转**

```

 /**
  * 是否开启自动旋转
  */
 public void setRotateViewAuto(boolean rotateViewAuto)

```

**9、一全屏就直接横屏**

```

 /**
  * 一全屏就锁屏横屏，默认false竖屏，可配合setRotateViewAuto使用
  */
 public void setLockLand(boolean lockLand) {
     this.mLockLand = lockLand;
 }

```

**10、播放速度**

目前只支持6.0以上

```

 /**
  * 播放速度，只支持6.0以上
  */
 public void setSpeed(float speed) {
     this.mSpeed = speed;
 }

```

**11、全屏时是否隐藏虚拟按键**

```

 /**
  * 全屏隐藏虚拟按键，默认打开
  */
 public void setHideKey(boolean hideKey) {
     this.mHideKey = hideKey;
 }

```


**12、是否需要显示流量提示,比如当前不是wifi环境**

```
 /**
  * 是否需要显示流量提示,默认true
  */
 public void setNeedShowWifiTip(boolean needShowWifiTip) {
     this.mNeedShowWifiTip = needShowWifiTip;
 }
```

**13、设置全屏/退出全屏的按键显示**
```
/**
 * 设置右下角 显示切换到全屏 的按键资源
 * 必须在setUp之前设置
 * 不设置使用默认
 */
public void setEnlargeImageRes(int mEnlargeImageRes)


/**
 * 设置右下角 显示退出全屏 的按键资源
 * 必须在setUp之前设置
 * 不设置使用默认
 */
public void setShrinkImageRes(int mShrinkImageRes)

```

**14、非全屏下，是否使能进度声音等触摸**

此设置在全屏无效，全屏如需要也禁止触摸，可参看StandardGSYVideoPlayer的```setNeedLockFull```或者setIsTouchWigetFull。

```
/**
 * 是否可以滑动界面改变进度，声音等
 */
public void setIsTouchWiget(boolean isTouchWiget) {
    this.mIsTouchWiget = isTouchWiget;
}
```
**15、全屏下，是否使能进度声音等触摸**
```
/**
 * 是否可以全屏滑动界面改变进度，声音等
 * 默认 true
 */
public void setIsTouchWigetFull(boolean isTouchWigetFull)
```

**16、增加setShowPauseCover接口**

```
/**
 * 是否需要加载显示暂停的cover图片
 * 打开状态下，暂停退到后台，再回到前台不会显示黑屏，但可以对某些机型有概率出现OOM
 * 关闭情况下，暂停退到后台，再回到前台显示黑屏
 *
 * @param showPauseCover 默认true
 */
public void setShowPauseCover(boolean showPauseCover)
```

**17、调整触摸滑动快进的比例**

```
/**
 * 调整触摸滑动快进的比例
 * @param seekRatio 滑动快进的比例，默认1。数值越大，滑动的产生的seek越小
 */
public void setSeekRatio(float seekRatio) 
```

**18、是否跟随系统旋转**

```
/**
 * 是否跟随系统旋转，false的话，系统禁止旋转也会跟着旋转
 * @param rotateWithSystem 默认true
 */
public void setRotateWithSystem(boolean rotateWithSystem)
```