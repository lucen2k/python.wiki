■問題
```
json_string = {
  "name": "nancy",
  "gender": "male",
  "age": 99
}
```
このようにJsonのままに定義すると値が変わった場合、2度目からはキャッシュが表示される

■解決
```python
import json

json_string = '''
{
  "name": "nancy",
  "gender": "male",
  "age": 99
}
'''

json_dict = json.loads(json_string)
```python
strで定義して、使うときにJsonに変換