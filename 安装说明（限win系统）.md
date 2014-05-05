如下由 机器人使用互助群（124603104）里的 子木 同学提供，非常感谢子木同学为开源做出的贡献！


一，下载安装golang开发运行环境，选择适合自己电脑操作系统的安装包，（或群共享中下载）建议安装在C盘。

http://code.google.com/p/go/downloads/list

二，下载安装git环境（或群共享中下载），然后安装。建议安装在C盘。

  http://msysgit.github.io/

  注意:windows下安装时一定要选择，把git路径加入到系统PATH中,否则后续安装无法找到git命令。

三，下载btcrobot然后解压，（或群共享中下载）建议解压到C盘根目录。

https://github.com/philsong/btcrobot/archive/master.zip

四，下载安装依赖库（这步需要先打开刚安装的Git Bash，然后一行一行的输入下面的命令），如果成功了会提示：finished

cd c:\btcrobot\thirdparty

sh getpkg

五，编译btcrobot（这步直接使用DOS命令或者直接双击install.bat都可以，建议使用DOS可以看到结果），如果成功了可以在btcrobot目录下看到新生成bin目录。

win键+R键，打开运行，然后输入cmd

在打开的新窗口中输入

cd c:\btcrobot

install.bat

这样便编译好了btcrobot

六、配置秘钥API文件

修改btcrobot/conf目录下的secret.sample文件名为secret.json

七、运行btcrobot。

双击btcrobot目录下的start.bat

一切顺利的话，btcrobot应该就启动了。

6、浏览器中查看

在浏览器中输入：http://127.0.0.1:9090

用默认用户名admin, 密码是123456 登录

应该就能开始自动化交易之旅了。

此时，你可以通过WEB界面配置各种参数，参数重启生效。

注：在第5步运行前可以根据需要修改conf目录里的配置，亦可在第6步配置。
