접속한 데이터베이스의 목록을 출력합니다. 데이터베이스의 목록을 출력하는 SQL 명령은 `select`입니다.

## Raw SQL 쿼리 실행
직접 SQL 명령문을 작성하여 목록을 출력할 수 있습니다.
`/src/database` 객체를 통하여 sql 쿼리를 실행 합니다.

```php
$stmt = $db->execute("SELECT * from board");
```

### 데이터 읽기
select는 데이터베이스로부터 데이터를 반환합니다. 반환된 데이터는 별도의 메소드를 사용하여 읽어 옵니다.
`fetch()`, `fetchAll()` 메소드를 제공합니다.

실습예제: select_01.php
```php
/**
 * 목록을 출력합니다.
 */
$stmt = $db->execute("SELECT * from board");
$rows = $db->fetchAll();
print_r($rows);
```

### 파라미터 입력
안정적인 sql 실행을 위하여 실행 문장과 값을 분리 하는 것이 좋습니다.  
`jinyDB`는 sql문장과 값을 분리하여 입력 처리 할 수 있는 `select()` 메소드를 지원합니다.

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

