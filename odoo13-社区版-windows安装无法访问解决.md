找到odoo13的安装目录例如：d:/odoo13.0
<br>
在以下目录中找到_strptime.py文件
<br>
D:\Odoo13.0\python\Lib\_strptime.py
<br>
将下面这句（locale.setlocale(locale.LC_ALL,'en')）添加到这句下面<br>
from _thread import allocate_lock as _thread_allocate_lock 大概22行的位置<br>
# locale.setlocale(locale.LC_ALL,'en')

