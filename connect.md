초기 데이터베이스 접속을 하는 방법에 대해서 설명을 합니다.

## 접속정보
`jinydb`가 데이터베이스에 접속을 하기 위해서는 DB 접속정보가 필요로 합니다. 접속 정보를 이용하여 데이터베이스에 접속을 하게 됩니다.

접속 정보는 배열 형태로 되어 있습니다.

```php
$dbinfo = [
    'dbname' => "apitest",
    'dbuser' => "apitest",
    'dbpass' => "123456"
];
```
`dbname`은 스키마 이름을 말합니다.

## 드라이버
`jinydb`는 PDO 방식을 응용하여 데이터베이스에 접속을 합니다.  
PHP에서 PDO에 접속을 하기 위해서는 먼저 `php.ini` 환경설정 파일에서 PDO 드라이버를 활성화 해주어야 합니다.

## 초기화1
`jinyDB`는 쉽게 데이터베이스 초기화 작업을 위한 헬퍼 함수를 제공합니다.

실습셈플: conn_01.php
```php
<?php
require "../../../../vendor/autoload.php";

// DB를 초기화 합니다.
$dbinfo = [
    'dbname' => "apitest",
    'dbuser' => "apitest",
    'dbpass' => "123456"
];

$db = \Jiny\Database\db_init($dbinfo);
if ($db) {
    echo "db 접속 성공";
} else {
    echo "db 접속 실폐";
}
```

헬퍼함수에 초기값 배열을 전달하면 됩니다. `db_init()` 함수는 `/src/Database 클래스`의 인스턴스를 생성하여 반환을 하는 역활을 수행합니다.

## 초기화2
DB 접속 정보를 외부의 별도 파일로 작성을 하여 공용사용 처리를 할 수 있습니다.  
다음과 같이 접속정보를 파일로 작성을 합니다.

실습셈플: dbconf.php
```php
<?php
/**
 * 데이터베이스 접속정보
 */
return [
    'dbname' => "apitest",
    'dbuser' => "apitest",
    'dbpass' => "123456"
];
```

작성한 DB접속 정보파일을 읽을 수 있는 별도의 헬퍼함수를 제공합니다.

실습셈플: conn_02.php
```php
<?php
require "../../../../vendor/autoload.php";

// DB를 초기화 합니다.
$dbinfo = \Jiny\Database\db_conf("dbconf.php");
$db = \Jiny\Database\db_init($dbinfo);
if ($db) {
    echo "db 접속 성공";
} else {
    echo "db 접속 실폐";
}
```
