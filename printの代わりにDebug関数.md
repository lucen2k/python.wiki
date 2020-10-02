* SQL確認するときに面倒なのでDebug関数作成
* SQL以外はTypeも表示

## Source
```python
def debug(v):
    if type(v) is str:
        print("■ debug:str> %s" % v)
    elif type(v) is int:
        print("■ debug:int> %s" % v)
    elif type(v) is pymysql.cursors.DictCursor:
        print("■ debug:sql> %s" % {v._last_executed})
    else:
        print("■ debug:%s %s" % (type(v), v))
```