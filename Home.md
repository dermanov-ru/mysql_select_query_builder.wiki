Я потом еще доработаю описание, чтобы видно было какой код создает какой запрос.
А без подключения к БД его тоже можно использовать - нужно только в конце связки вызывать getSql(), а не фетч - и будет финальный запрос.

Например:
```
$selectBuilder = new SelectQueryBuilder("b_iblock_element");

$sql = $selectBuilder
    ->min("sort")
    ->max("sort")
    ->avg("sort")
    ->count("sort")
    ->getSql();

echo '<pre><=== \$sql ===></pre><pre>' . print_r($sql, 1) . '</pre><pre><\=== \$sql ===></pre>';
```