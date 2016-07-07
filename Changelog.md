### 1.2.10 - 1.3.0
* Subclasses of ImageRequest have been removed. Now all actions are composed through a standard ImageRequest instance.
* ImageRequest(Context, String) constructor removed in favor of more precise targeting via setTargetUrl(String), setTargetAsset(String), setTargetResource(int), setTargetFile(File).

### 1.2.9 - 1.2.10
* Gif support added with GifRequest via [android-gif-drawable](https://github.com/koral--/android-gif-drawable)