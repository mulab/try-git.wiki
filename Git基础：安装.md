# Git基础：安装

仅介绍Windows，Linux，Mac OS上的Git软件的安装（什么你要在iOS和Android上装git？）

## Linux
在各Linux发行版的软件源中都有Git。

如Fedora和Cent OS
```bash
sudo yum install git
```
Debian和Ubuntu
```bash
sudo apt-get install git
```

## Mac
你需要安装XCode Command Line Tools（事实上这是你做各种开发都必须的工具）

在Terminal中直接输入git，会直接提示你安装Command Line Tools。

当然你也可以使用[Homebrew](https://brew.sh)来安装Git并覆盖原有的Git，这通常会比Command Line Tools中的更新。

## Windows
最好的选择是使用Git for Windows（也叫做msysGit），[点此下载](https://git-scm.com/download/win)。

在安装的时候根据需要选择只使用Git Bash（不加入Path），或者Use Git from Windows CMD（把git加入Path），或者Use Git and Unix tools from Windows CMD（把git和其他unix命令加入Path）。

之后选择checkout as-is, commit Unix-style line endings（请**绝对不要**使用checkout windows style），这一项主要用于处理windows上和unix平台上的换行符差异。

**For Windows 10 Users**
如果你平时使用的环境是Bash on Windows，在bash中可以直接使用apt-get安装。

## 图形界面工具
完全不推荐Github的客户端。

推荐在Windows和Mac平台上的SourceTree。Linux用户请自求多福。

请不要完全依赖git图形界面工具，你需要熟练掌握git命令行用法才能对git本身有足够的了解，并完成一些复杂的高级功能。