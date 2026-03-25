这个dsp例程是语音处理的stft+ola过程，输入语音经过分帧，加窗，stft变到频域，在频域进过简单处理（/2），再经过istft,ola恢复到时域语音信号。

输入输出语音信号都可以实时在pc端看到。
这个例子中，输出（第一通道）比输入（第二通道）的能量小6dB左右。

# 1.编译

1)把代码打包成一个zip文件，例如app.zip

2)打开网址

[http://ca.ccszxc.xin:61457/](http://ca.ccszxc.xin:61457/)

登录

3)选择文件app.zip（就是刚才的压缩包）

4)上传并编译

编译如果正常，会得到用于加载到dsp的压缩包，否则会显示出错的原因以及出错位置

5)下载

编译完成后，会有一个下载链接，点击下载

# 2.加载和运行

压缩包里面有三个文件，log.txt, code.bin, data.bin

log.txt是编译的日志

code.bin是需要加载的代码段

data.bin是需要加载的数据段


用dsp的下载工具下载到dsp即可运行。



# 3.开发板链接

以上代码需要在dsp开发板中才能运行。[https://m.tb.cn/h.i50vpmC?tk=CxrUUBai3bu tG-#22&gt;lD](https://m.tb.cn/h.i50vpmC?tk=CxrUUBai3bu%20tG-#22>lD%20)，内附加载、调试工具以及教程