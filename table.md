기본적으로 `데이터베이스`를 사용하기 위해서는 먼저 `테이블`이 생성되어 있어야 합니다.
`jinyDB`는 다양한 방식으로 테이블을 생성할 수 있습니다.

* row쿼리
* 쿼리빌더

## 테이블 목록
데이터 베이스의 테이블의 전체 목록을 출력합니다. 

실습파일: table_list.php
```php
/**
 * 테이블 목록 표시
 */

$tables = $db->show('TABLES');
print_r($tables);
```

목록을 배열값으로 반환 받습니다.

---

## SQL 쿼리 실행
sql 명령에 익숙한 개발자라면 raw쿼리를 직접 작성하여 테이블을 생성할 수 있습니다. sql의 `create` 키워드는 테이블을 생성하는 명령어 입니다.

다음과 같이 sql 문장을 문자열로 작성을 합니다. 작성된 sql 문장을 실행해 주시면 됩니다.

실습파일: create_01.php
```php
$query = "CREATE TABLE board1 (
    `id` INT NOT NULL AUTO_INCREMENT,
    `title` varchar(255),
    `CREATED_AT` datetime,
    `UPDATED_AT` datetime,
    PRIMARY KEY(id)
    ) ENGINE=InnoDB CHARSET=utf8";

$stmt = $db->execute($query);
```

### 필수 컬럼필드
`jinyDB`는 효율적인 데이터를 관리하기 위해서 몇개의 필수 필드를 포함하고 있습니다.

```sql
`CREATED_AT` datetime,
```

`CREATED_AT`은 데이터의 최초 삽입 시간정보를 기록합니다.

```sql
`UPDATED_AT` datetime,
```
`UPDATED_AT`은 데이터의 수정 시간 정보를 기록합니다.

### 실행
`/src/database` 클래스의 `execute()`메소드는 입력받은 raw 쿼리를 실행하는 역활을 수행합니다.  
statement 객체를 반환합니다.

---

## 테이블 삭제
생성된 테이블을 삭제합니다. 쉽게 생성된 테이블을 삭제할 수 있는 메소드를 제공합니다.

### 쿼리빌더 삭제
쿼리빌더를 사용하는 경우, 선택한 테이블을 삭제할 수 있습니다.

```php
$db->table("board")->drop()->run();
```
쿼리 빌더는 선택된 테이블만 삭제가 가능합니다.

### raw 쿼리 실행
쿼리빌더를 이용하지 않고 다른 테이블도 삭제가 가능합니다. `/src/database` 객체를 통하여 테이블을 삭제합니다.  
`dropTable()` 메소드는 다양한 테이블을 동시에 삭제할 수 있습니다. 매개변수로 삭제하고자 하는 테이블명을 입력하면 됩니다.

```php
/**
 * 테이블 삭제
 */
$db->dropTable("board");
```

`dropTable()` 메소드는 mixed 타입의 인자값을 처리 할 수 있습니다.  
여러개의 테이블을 동시에 삭제를 할 경우에는 배열로 테이블 명을 선택하시면 됩니다.

```php
$db->dropTable(['board1','board2','board3']);
```

---

## 쿼리빌더1
`jinyDB`에서 두번째로 테이블을 생성하는 방법은 쿼리빌더를 이용하는 것입니다. 
쿼리빌더는 자동적으로 SQL쿼리를 생성하여 줍니다.

### 쿼리빌더 객체
쿼리 빌더를 사용하기 위해서는 먼저 빌더 인스턴스를 생성하여야 합니다. 빌더 인스턴스의 생성은 `table()` 메소드를 호출합니다.

```php
$build = $db->table("board1"); // 쿼리빌더 생성
```
위의 예는 `board1` 이름을 가지는 테이블에 대하여 쿼리 빌더를 작성하겠다는 의미 입니다. 또는 다음과 같이 작업할 테이블명을 별도로 지정할 수도 있습니다.

```php
$build = $db->table()->setTable("board1"); // 쿼리빌더 생성
```

`table()` 메소드는 쿼리빌더 객체를 반환합니다.

### 필드설정
쿼리 빌더로 테이블을 생성하기 위해서는 생성하고자 하는 필드의 정보 목록이 필요로 합니다.  
필드 정보는 연상배열로 작성을 하도록 합니다.

```php
$fields = [
    'id'=>'int(11)',
    'title'=>'varchar(255)',
    'created_at'=>'datetime',
    'updated_at'=>'datetime'
];
$build->setFields($fields); // 필드적용
```
키는 필드의 이름이며, 값은 필드의 타입을 의미합니다.  
쿼리빌더에게 필드를 적용합니다.

### 테이블 속성
필요에 따라서 테이블의 속성을 추가로 지정을 할 수 있습니다.

```php
$build->engine("InnoDB")->charset("utf8");
```

### create 쿼리생성
쿼리빌더를 통하여 테이블 생성에 대한 쿼리를 생성 반환 받을 수 있습니다.

```php
$query = $build->create();
```

생성된 쿼리를 `getQuery()` 메소드를 이용하여 값을 받을 수 있습니다.

```php
$query = $build->create()->getQuery();
echo $query;
```

생성한 쿼리를 실행합니다.

```php
// 생성된 쿼리를 실행합니다
$build->run();
```




### 쿼리빌더 테이블 생성 실습
앞에서 학습한 메소드와 설정방법을 통하여 테이블을 생성하는 방법에 대해서 실습합니다.

실습파일: create_02.php
```php
<?php
require "../../../../vendor/autoload.php";

// DB를 초기화 합니다.
$dbinfo = \Jiny\Database\db_conf("dbconf.php");
$db = \Jiny\Database\db_init($dbinfo);
if ($db) {
    echo "db 접속 성공\n";
} else {
    echo "db 접속 실패\n";
}

/**
 * 쿼리빌더 
 */
$build = $db->table("board2"); // 쿼리빌더 생성

$fields = [
    'id'=>'int(11)',
    'title'=>'varchar(255)',
    'created_at'=>'datetime',
    'updated_at'=>'datetime'
];
$build->setFields($fields); // 필드적용

$build->engine("InnoDB")->charset("utf8");
$query = $build->create()->getQuery();
echo $query;

// 생성된 쿼리를 실행합니다
$build->run();

/**
 * 테이블 목록 표시
 */
$tables = $db->show('TABLES');
print_r($tables);
```

## 쿼리빌더2
쿼리빌더1 실습방법은 빌더 객체에 필드를 설장하여 테이블 생성 SQL을 작성하였습니다.
간단하게 직접 필드 배열을 매개변수로 전달하여 생성을 할 수도 있습니다.

실습파일: create_03.php
```php
<?php
require "../../../../vendor/autoload.php";

// DB를 초기화 합니다.
$dbinfo = \Jiny\Database\db_conf("dbconf.php");
$db = \Jiny\Database\db_init($dbinfo);
if ($db) {
    echo "db 접속 성공\n";
} else {
    echo "db 접속 실패\n";
}

/**
 * 쿼리빌더 
 */
$build = $db->table("board3"); // 쿼리빌더 생성

$fields = [
    'id'=>'int(11)',
    'title'=>'varchar(255)',
    'created_at'=>'datetime',
    'updated_at'=>'datetime'
];

$build->create($fields)->run();

/**
 * 테이블 목록 표시
 */
$tables = $db->show('TABLES');
print_r($tables);
```

---

## 테이블 정보
`/src/database`의 `desc()`메소드는 테이블의 정보를 읽어 옵니다.

```php
desc(테이블명) : array
```

실습 예제코드 : table_desc.php
```php
// board2 테이블의 정보를 확인합니다.
if(!$desc = $db->desc('board2')) {
    echo "테이블의 정보를 읽어 올 수 없습니다.";
    exit;
}
print_r($desc);
```

---

## 테이블 확인
테이블 중복 및 존재여부를 확인할 수 있습니다.

실습예제 : table_exist.php
```php
/**
 * board 테이블 존재 여부를 확인합니다.
 */
if($db->isTable('board')) {
    echo "테이블이 존재합니다.";
} else {
    echo "테이블이 없습니다.";
}
```