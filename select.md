접속한 데이터베이스의 목록을 출력합니다. 데이터베이스의 목록을 출력하는 SQL 명령은 `select`입니다.

## Raw SQL 쿼리 실행
직접 SQL 명령문을 작성하여 목록을 출력할 수 있습니다.
`/src/database` 객체를 통하여 sql 쿼리를 실행 합니다.

### Query 직접입력
직접 SQL 쿼리를 작성하여 입력을 합니다.

```php
$db->execute("SELECT * from board");
```
`execute()` 메소드는 입력된 쿼리를 실행합니다.

### 데이터 읽기
select는 데이터베이스로부터 데이터를 반환합니다. 반환된 데이터는 별도의 메소드를 사용하여 읽어 옵니다. `fetch()`, `fetchAll()` 메소드를 제공합니다.

실습예제: select_01.php
```php
/**
 * 목록을 출력합니다.
 */
$stmt = $db->execute("SELECT * from board");
$rows = $db->fetchAll();
print_r($rows);
```

`execute()` 메소드는 쿼리를 실행후 자신(this)의 객체를 반환합니다. 따라서 명령을 실행후에 체인연결을 통하여 바로 명령을 실행할 수 있습니다.

```php
$rows = $db->execute("SELECT * from board")->fetchAll();
print_r($rows);
```

### 파라미터 입력
안정적인 sql 실행을 위하여 실행 문장과 값을 분리 하는 것이 좋습니다.  
`jinyDB`는 sql문장과 값을 분리하여 입력 처리 할 수 있는 `select()` 메소드를 지원합니다.

실습예제: select_02.php
```php
/**
 * 목록을 출력합니다.
 */
$query = "SELECT * from board where id=:id";
$data = [
    'id' => 1
];

$rows = $db->select($query, $data)->fetchAll();
print_r($rows);
```

---

## 쿼리빌더
직접 SQL을 작성하지 않고, 쿼리 빌더를 사용하여 데이터를 조회할 수 있습니다.
`table` 메소드는 쿼리 빌더 실행을 위한 테이블을 선택합니다. 또한 반환 값으로 쿼리 빌더의 `인스턴스`를 반환하게 됩니다.
쿼리 빌더가 선택이 된 후에는 `select()` 서브 메소드를 실행을 할 수 있습니다. 

실습예제: select_03.php
```php
/**
 * 목록을 출력합니다.
 */
// 쿼리빌더 테이블 선택
$builder = $db->table("board");

// 필드 선택
$fields = ['regdate','title'];
$query = $builder->select($fields)->getQuery();
echo $query."\n";

$rows = $builder->run()->fetchAll();
print_r($rows);
```

쿼리빌더의 `select()`는 출력될 필드명만을 배열로 인자값을 받습니다.  

---

## 조건추가
where 쿼리 조건을 추가 합니다. 조건을 추가할 수 있는 `where()`메소드를 제공합니다.

실습예제: select_05.php
```php
/**
 * 목록을 출력합니다.
 */
// 쿼리빌더 테이블 선택
$builder = $db->table("board");

// 필드 선택
$fields = ['regdate','title'];
$query = $builder->select($fields)->getQuery();
echo $query."\n";

// 조건추가
$where = ['id'=>1];
$query = $builder->where($where)->getQuery();
echo $query."\n";

// 쿼리 실행
$rows = $builder->run($where)->fetchAll();
print_r($rows);
```

select 쿼리를 빌드후, `where()` 메소드를 호출하면, where 조건이 추가 됩니다. 
인자값으로 조건 배열값을 전달합니다.

where 조건은 and 로 연결됩니다.

---

## 제한설정
데이터를 조회할 경우 일부 영역부분만을 선택할 수 있습니다. limit 명령을 추가합니다. 
생성된 쿼리문에서 `limit()` 메소드를 호출합니다.

```php
$query = $builder->limit(5, 0)->getQuery();
echo $query."\n";
```

## 테이블 자동생성
테이터를 조회하기 위해서는 테이블이 존재하여야 합니다. 검색할 테이블이 존재하지 않는 경우 `select` 쿼리는 오류(42S02)를 발생하게 됩니다.

`jinyDB`는 select 쿼리 실행히 테이블이 존재하지 않으면, 자동으로 생성을 처리할 수 있는 옵션을 제공합니다.

쿼리를 실행하기 전에 `createAuto()`메소드를 호출합니다.

실습예제: select_06.php
```php
$builder->createAuto()->run();
```
테이블의 데이터 조회시 테이블이 없는 경우, 조회한 필드를 기반으로 자동적으로 테이블을 생성합니다.

자동 기능을 비활성화도 가능합니다. 인자값으로 false를 전달 하면 됩니다.

```php
createAuto(false);
```

## 컬럼매칭
선택한 필드만 데이터를 조회 할 수 있습니다. 선택 컬럼 필드가 일치하지 않는 경우 오류(42S22)를 발생합니다.

실습예제: select_07.php
```php
$builder->fieldAuto()->run();
```

자동 기능을 비활성화도 가능합니다. 인자값으로 false를 전달 하면 됩니다.

```php
fieldAuto(false);
```

## 1줄 읽기
특정 컬럼 id만 선택하여 읽을 수 있습니다.

select_08.php
```php
/**
 * 목록을 출력합니다.
 */
// 쿼리빌더 테이블 선택
// 존재하지 않는 테이블을 선택합니다.
$builder = $db->table("board5");

// 필드 선택
$fields = ['regdate','title','aaa'];
$query = $builder->selectId($fields)->getQuery();
echo $query."\n";

$builder->run(['id'=>3]);
$rows = $builder->fetch();
print_r($rows);
```