安装Python
**_Sorry.This Chinese page._**

- 想要安装首先要有一些材料：
- -  Python3

- 这里认为您已经有一下条件：
- - Windows7以上版本 or Linux or Mac OS X
- - 64位系统
0. 
- Python 3下载：
- - [Windows7-8-8.1-10](https://www.python.org/ftp/python/3.7.3/python-3.7.3.exe)
- - [Windows10（tips:不要使用垃圾网银应用）（PS:不推荐）](https://www.microsoft.com/store/apps/9NJ46SX7X90P?ocid=badge/)
- - [Linux （提示：大部分Linux发行版都附带Python 3）](https://www.python.org/downloads/source/)
- - Mac OS X （提示：您的Max OS X可能已经自带Python 3）
- Python 3安装：
- 勾选【Add Python3.7 to PATH】
- ![安装0-1](https://images.gitee.com/uploads/images/2019/0527/102048_392dd004_1641162.png "屏幕截图.png")
- 对电脑管理员索要管理员权限。
- ![0-2](https://images.gitee.com/uploads/images/2019/0527/102338_5bbc6d11_1641162.png "屏幕截图.png")
- 点击0-3打圈按钮（没有的话就算了）
- ![0-3](https://images.gitee.com/uploads/images/2019/0527/102622_54d1413c_1641162.png "屏幕截图.png")

Linux:
- 打开终端
1. `apt-get install python3`
2. `apt-get install python3-pip`
3. `pip3 install packagename`
4. `apt-get install libjpeg-dev libfreetype6-dev zlib1g-dev libpng12-dev`
5. `pip3 install pillow`

Mac OS X:
- 打开 Homebrew
1. `brew install pyenv`

> 设置默认路径

> export PYENV_ROOT="$HOME/.pyenv" 

> export PATH="$PYENV_ROOT/bin:$PATH"

> eval "$(pyenv init -)"

2. 打开终端
3. `pyenv install --list`
4. 选择版本
5. `pyenv install 【你要的版本】`
6. 查看版本
7.`pyenv versions`
8. 接着输入这两行
9. `pyenv global 【Python版本】`
10. `pyenv rehash`
11. 检查一下版本
12. `python --version python 【Python版本】`