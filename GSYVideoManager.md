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

### 1.5.6
* 修复了mUrl再error后为空的问题。
* 增加了GSYVideoManager的option配置接口。

```
/**
 * 设置IJK视频的option
 */
public void setOptionModelList(List<VideoOptionModel> optionModelList)
```