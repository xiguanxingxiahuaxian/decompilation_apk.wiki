# xiaoma @2017_6_27
 ##  编写关于android apk反编译的的说明：
  借鉴博客：http://blog.csdn.net/u014763302/article/details/51591159
  下载了他的工具包。
  
  ## #实践出真知，我按照他的博客，亲自试了一下，有些不同的地方，自己记录了下来。
  下面是cmd的操作记录： fby 是自己建立的文件夹，里面都是博主的文件。
      // 根据他的博客，将工具里的压缩包页解压了后，首先执行此步骤，修改了他的工具apptool去掉了他版本号，然后执行下面这句 
         E:\fby>apktool d app-release1.apk
         结果：
         I: Using Apktool 2.1.1 on app-re
         I: Loading resource table...
         I: Decoding AndroidManifest.xml
         I: Loading resource table from f
         apk
        I: Regular manifest package...
        I: Decoding file-resources...
        I: Decoding values */* XMLs...
        I: Baksmaling classes.dex...
        I: Copying assets and libs...
        I: Copying unknown files...
        I: Copying original files...
    ##   //成功的解压了文件，可以看到一些资源文件等，但是有class都是以.smali 结尾的
      //接下来执行这句
       E:\fby\dex2jar-2.0>d2j-dex2jar ../app-release1.apk  
    ##    于是就在 dex2jar-2.0获得一个文件：app-release1-dex2jar.jar这个文件，这时候就可以用博主的文件jd-gui那个文件了，打开.exe
       然后打开app-release1-dex2jar.jar 就可以看到class文件了，到这里反编译结束了。  修改后的文件我打算放入此仓库，有兴趣的可以试        试。
    