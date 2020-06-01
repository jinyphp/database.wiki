# Raw 쿼리를 실행
직접 작성한 raw SQL 쿼리를 실행할 수 있습니다.

```php
$db->execute($query);
```

데이터베이스의 `execute()` 메소드는 PDO 실행의 결과 `statement` 객체를 반환을 합니다.


예제파일 : execute.php
```php
<?php
const ROOT = "";
require __DIR__.ROOT."/vendor/autoload.php";

// DB를 초기화 합니다.
const DBINFO = "dbconf.php";
$db = \Jiny\Database\db_init(DBINFO);

$rows = $db->execute("SELECT * FROM board5")->fetchAll();;
print_r($rows);
```


