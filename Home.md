常用Q&A

1.关于Levenshtein模块安装出错
Levenshtein是用于计算编辑距离的,如果pip install python-Levenshtein失败 请执行:
sudo yum groupinstall "Development Tools"
sudo yum install python-devel
pip install --upgrade pip
之后重试pip3 install python-Levenshtein

2.关于ModuleNotFoundError: No module named '_ctypes'
sudo yum -y install libffi-devel