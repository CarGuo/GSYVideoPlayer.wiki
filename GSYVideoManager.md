### GSYVideoManager
 

　视频播放管理器，单例，实际上真正播放视频的是它，由它统一分发到对应的播放UI上。

**1、清除默认的缓存**

```
/**
 * 删除默认所有缓存文件
 */
public static void clearAllDefaultCache(Context context)

/**
 * 删除url对应默认缓存文件
 */
public static void clearDefaultCache(Context context, String url)
```
**2、全局暂停和继续播放**

一般用在列表所有的Activity或Fragment，静态接口。

```
/**
 * 暂停播放
 */
public static void onPause()

/**
 * 恢复播放
 */
public static void onResume()
```

**3、获取多媒体播放器**
```
public AbstractMediaPlayer getMediaPlayer() {
    return mediaPlayer;
}

```

**4、获取视频宽高**

需要视频加载准备完成后。

```
public int getCurrentVideoWidth()

public int getCurrentVideoHeight()

```

**5、播放的TAG和位置**

防止列表错位与记录。

```
public String getPlayTag()

public void setPlayTag(String playTag)

public int getPlayPosition() 

public void setPlayPosition(int playPosition) 

```


**6、设置播放器类型**
```
/**
 * 设置了视频的播放类型
 * GSYVideoType IJKPLAYER = 0 or IJKEXOPLAYER = 1;
 */
public void setVideoType(Context context, int videoType)
```
**7、是否需要静音**
```
/**
 * 是否需要静音
 */
public void setNeedMute(boolean needMute)
```

**8、option配置接口**

```
/**
 * 设置IJK视频的option
 */
public void setOptionModelList(List<VideoOptionModel> optionModelList)
```


**9、增加超时接口**

```
/**
 * 是否需要在buffer缓冲时，增加外部超时判断
 *
 * 超时后会走onError接口，播放器通过onPlayError回调出
 *
 * 错误码为 ： BUFFER_TIME_OUT_ERROR = -192
 *
 * 由于onError之后执行GSYVideoPlayer的OnError，如果不想触发错误，
 * 可以重载onError，在super之前拦截处理。
 *
 * public void onError(int what, int extra){
 *     do you want before super and return;
 *     super.onError(what, extra)
 * }
 *
 * @param timeOut          超时时间，毫秒 默认8000
 * @param needTimeOutOther 是否需要延时设置，默认关闭
 */
public void setTimeOut(int timeOut, boolean needTimeOutOther) {
    this.timeOut = timeOut;
    this.needTimeOutOther = needTimeOutOther;
}

```

**10、动态加载so接口**


```
/**
 * 设置自定义so包加载类
 * 需要在instance之前设置
 */
public static void setIjkLibLoader(IjkLibLoader libLoader)
```