1.Windows系统安装Tornado（全局安装）

方式一：工具安装
```powershell
# 互联网环境，使用豆瓣镜像源
> pip install -i https://pypi.douban.com/simple
```
方式二：源码安装
```powershell
# 互联网环境，下载软件
https://files.pythonhosted.org/packages/cf/44/cc9590db23758ee7906d40cacff06c02a21c2a6166602e095a56cbf2f6f6/tornado-6.1.tar.gz
# 解压软件包，安装软件
> cd tornado-6.1
> python setup.py install
```

2.MacOS系统安装Tornado（全局安装）

方式一：工具安装
```powershell
# 互联网环境，使用豆瓣镜像源
> pip install -i https://pypi.douban.com/simple
```

方式二：源码安装
```powershell
# 互联网环境，下载软件
$ sudo wget https://files.pythonhosted.org/packages/cf/44/cc9590db23758ee7906d40cacff06c02a21c2a6166602e095a56cbf2f6f6/tornado-6.1.tar.gz
# 解压软件包，安装软件
$ sudo cd tornado-6.1
$ sudo python setup.py install
```


3.Linux系统安装Tornado（全局安装）

方式一：工具安装
```powershell
# 互联网环境，使用豆瓣镜像源
$ sudo pip install -i https://pypi.douban.com/simple
```

方式二：源码安装
```powershell
# 互联网环境，下载软件
$ sudo curl -L -O https://github.com/facebook/tornado/archive/v3.1.0.tar.gz
# 解压安装包，安装软件
$ sudo tar xvzf v3.1.0.tar.gz
$ sudo cd tornado-3.1.0
$ sudo python setup.py build
$ sudo python setup.py install
```
