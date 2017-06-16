### StandardGSYVideoPlayer

　标准播放器，继承于GSYVideoPlayer，可以直接使用。

　因为标准播放器的暂停可播放是使用了动画按键，不喜欢的可以继承播放器后，重载方法```updateStartImage```，可参看DEMO的```LandLayoutVideo```。

**1、开始播放**
```
public void startPlayLogic() 
```


**2、设置视频状态回调**
```
public void setStandardVideoAllCallBack(StandardVideoAllCallBack standardVideoAllCallBack) 
```

**3、设置封面**
```
/***
 * 设置封面
 */
public void setThumbImageView(View view) 
```

**4、清除封面**
```

/***
 * 清除封面
 */
public void clearThumbImageView()
```


**5、一些可自定义设置的UI效果**

```
/**
 * 底部进度条-弹出的
 */
public void setBottomShowProgressBarDrawable(Drawable drawable, Drawable thumb) 

/**
 * 底部进度条-非弹出
 */
public void setBottomProgressBarDrawable(Drawable drawable)

/**
 * 声音进度条
 */
public void setDialogVolumeProgressBar(Drawable drawable)


/**
 * 中间进度条
 */
public void setDialogProgressBar(Drawable drawable)
/**
 * 中间进度条字体颜色
 */
public void setDialogProgressColor(int highLightColor, int normalColor)
```

**6、点击封面是否可以播放**
```
/**
 * 是否点击封面可以播放
 */
public void setThumbPlay(boolean thumbPlay)

```

**7、全屏是否需要锁定触摸**
```
/**
 * 是否需要全屏锁定屏幕功能
 * 如果单独使用请设置setIfCurrentIsFullscreen为true
 */
public void setNeedLockFull(boolean needLoadFull)
```

**8、全屏锁屏按键的点击**

```
/**
 * 锁屏点击
 */
public void setLockClickListener(LockClickListener lockClickListener);
}

```


**9、设置触摸显示控制ui的消失时间接口**


```
/**
 * 设置触摸显示控制ui的消失时间
 * @param dismissControlTime 毫秒，默认2500
 */
public void setDismissControlTime(int dismissControlTime)
```