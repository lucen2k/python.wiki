Pythonの魅力だな

### python
```python
csv = [str(v) if v!=None else '' for v in value]
```

### php
```php
foreach ($value as $v) {
	if ($v != 'None') {
		$csv = $v;
	} else {
		$csv = '';
	}
}
```
phpでもちょっとは簡略できる
```php
foreach ($value as $v) {
	$csv = ($v != 'None')? $v: '';
}
```