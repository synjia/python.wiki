python连接mysql删除重复数据
---
```
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker

DBSession=sessionmaker(bind=engine)
session=DBSession()
session.execute("delete from {} WHERE preday=:preday and observe_date=:observe_date_str and decision=:decision".format(table_name),{'preday':preday,'observe_date_str':observe_date_str,'decision':decision})
session.commit()
session.close()
```

python连接gbase异常
---
解决方法：修改这个文件/opt/anaconda2/envs/py36/lib/python3.6/site-packages/sqlalchemy/dialects/mysql/base.py
```
    def get_isolation_level(self, connection):
        cursor = connection.cursor()
        if self._is_mysql and self.server_version_info >= (5, 7, 20):
            cursor.execute("SELECT @@transaction_isolation")
        else:
            cursor.execute("SELECT @@tx_isolation")
        val = cursor.fetchone()[0]
        cursor.close()
        if util.py3k and isinstance(val, bytes):
            val = val.decode()
        return val.upper().replace("-", " ")
```
成
```
    def get_isolation_level(self, connection):
        cursor = connection.cursor()
        if self._is_mysql and self.server_version_info >= (**11**, 7, 20):
            cursor.execute("SELECT @@transaction_isolation")
        else:
            cursor.execute("SELECT @@tx_isolation")
        val = cursor.fetchone()[0]
        cursor.close()
        if util.py3k and isinstance(val, bytes):
            val = val.decode()
        return val.upper().replace("-", " ")
```