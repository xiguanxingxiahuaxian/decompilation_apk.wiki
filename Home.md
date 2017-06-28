 # xiaoma @2017_6_27
 ####  编写关于android apk反编译的的说明：
 借鉴博客：[地址](http://blog.csdn.net/u014763302/article/details/51591159)
 下载了他的工具包。
  #### 实践出真知，我按照他的博客，亲自试了一下，有些不同的地方，自己记录了下来。
  下面是cmd的操作记录：fby 是自己建立的文件夹，里面都是博主的文件。
  根据他的博客，将工具里的压缩包页解压了后，首先执行此步骤，修改了他的工具apptool去掉了他版本号，然后执行下面这句 
       <P>  E:\fby>apktool d app-release1.apk</P>
       <P>  结果：</P>
       <P>I: Using Apktool 2.1.1 on app-re</P>
        <P> I: Loading resource table...</P>
        <P> I: Decoding AndroidManifest.xml</P>
         <P>I: Loading resource table from f</P>
       <P>  apk</P>
       <P> I: Regular manifest package...### </P>
       <P> I: Decoding file-resources...</P>
       <P> I: Decoding values */* XMLs...</P>
       <P> I: Baksmaling classes.dex...</P>
        <P>I: Copying assets and libs...</P>
       <P> I: Copying unknown files...</P>
       <P> I: Copying original files...</P>
       </P>
     <P>  成功的解压了文件，可以看到一些资源文件等，但是有class都是以.smali 结尾的接下来执行这句</P>
      <P>  E:\fby\dex2jar-2.0>d2j-dex2jar ../app-release1.apk  </P>
      <P>于是就在 dex2jar-2.0获得一个文件：app-release1-dex2jar.jar这个文件，这时候就可以用博主的文件jd-gui那个文件了，打开.exe</P>
     <P> 然后打开app-release1-dex2jar.jar 就可以看到class文件了，到这里反编译结束了。  修改后的文件我打算放入此仓库，有兴趣的可以试试。</P>
    