常用Q&A

1.关于Levenshtein模块安装出错
Levenshtein是用于计算编辑距离的,如果pip install python-Levenshtein失败 请执行:
sudo yum groupinstall "Development Tools"
sudo yum install python-devel
pip install --upgrade pip
之后重试pip3 install python-Levenshtein

2.关于ModuleNotFoundError: No module named '_ctypes'
sudo yum -y install libffi-devel

3.关于tools中的create_user.py脚本使用方法  
1)首先启动python虚拟环境:  
source /startalk/search/venv/bin/activate  
2)修改一些用户信息:
vim /startalk/search/tools/create_user.py  
修改第5行中的项目路径, 以及第23行开始的用户信息. host_id需要与用户的域id对应.  
脚本默认搜索项目的路径为 /startalk/search, 老版本startalk可能默认存储于/startalk/download/qtalk_search中, 请大家确认清楚后再使用脚本  
3)退出vim, 执行脚本
:q
python3 /startalk/search/tools/create_user.py 
成功后应能看到 用户___创建完毕的信息
