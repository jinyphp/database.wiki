등록된 데이터를 수정합니다.

## Raw 쿼리 실행
직접 SQL 쿼리를 작성하여 데이터를 수정할 수 있습니다.

### query 직접입력
`/src/database` 객체를 통하여 sql 쿼리를 실행 합니다.

실습예제: update_01.php
```php
/**
 * 데이터를 수정합니다.
 */
$db->execute("UPDATE board SET title='abcd' where id=1");
```

직접 sql 문장과 값을 입력하여 데이터를 갱신 합니다.

### 파라미터 입력
안정적인 sql 실행을 위하여 실행 문장과 값을 분리 하는 것이 좋습니다.  
`jinyDB`는 sql문장과 값을 분리하여 입력 처리 할 수 있는 `update()` 메소드를 지원합니다.

실습예제: update_02.php
```php
/**
 * 데이터를 수정합니다.
 */
$query = "UPDATE board SET title=:title where id=:id";
$data = [
    'id' => 1,
    'title' => 'hello world'
];

$stmt = $db->update($query, $data);
```

### 업데이트 결과확인
갱신 작업후의 결과 성공 여부를 확인할 수 있습니다.  
`update()`은 명령 실행후 stmt 결과를 내부에 저장합니다. 저장되어 있는 결과를 이용하여 성공 여부를 확인할 수 있습니다.

```php
if($db->updateCheck()) {
    echo "성공";
} else {
    echo "실패";
}
```

---

## 쿼리빌더
쿼리 빌더를 이용하여 데이터를 갱신 하는 방법을 제공합니다.

### 전체갱신

실습예제: update_03.php
```php
// 쿼리빌더 객체를 생성합니다.
$db->table("board");

// 갱신할 데이터를 선택합니다.
$data = [
    'title' => 'hello world02'
];
$builder = $db->table("board")->updateAll($data);
$query = $builder->getQuery();
echo $query;

// 생성된 쿼리를 기반으로 갱신을 처리합니다.
$builder->run($data);
```

조건이 없는 갱신은 전체 데이터를 갱신합니다. 조심하여 사용을 해야 합니다.

### id 갱신
가장 많이 사용하는 갱신은 특정 데이터 한개만을 변경하는 작업 입니다.
특정 데이터를 선택하는 조건으로 `프라이머리키`를 사용합니다.

이를 위하여 특별한 `updateId()`메소드를 지원합니다.
이 메소드를 사용하기 위해서는 전달되는 배열값에 `id` 항목이 존재하여야 합니다.

```php
// 쿼리빌더 객체를 생성합니다.
$db->table("board");

// 갱신할 데이터를 선택합니다.
$data = [
    'id'=>1,
    'title' => 'hello world03'
];
$builder = $db->table("board")->updateId($data,1);
$query = $builder->getQuery();
echo $query;

$builder->run($data);
```

---

## 테이블 자동생성
갱신요청시 테이블이 없는 경우 자동으로 테이블을 생성합니다.


## 필드 생성
필드를 자동 추가하여 데이터를 갱신합니다.

```php
$builder->fieldAuto()->run($data);
```









---



### Id 값을 이용한 갱신처리

```php
// 아디디 갱신
$data1 = [
    'regdate' => date('Y-m-d H-i:s'),
    'title' => '수정11111111111111'
];

$db->update($table, $data1, 1);
```

### query 갱신

```php
// 아디디 갱신
$data1 = [
    'regdate' => date('Y-m-d H-i:s'),
    'title' => '수정222'
];

$db->update($table, $data1,"id=2");
```

### 조건배열 결합

```php
// 아디디 갱신
$data1 = [
    'regdate' => date('Y-m-d H-i:s'),
    'title' => '수정22222222'
];

$db->update($table, $data1,['id'=>2, 'bbb'=>'test']);
```

### 전체 갱신

```php
// 아디디 갱신
$data1 = [
    'regdate' => date('Y-m-d H-i:s'),
    'title' => '수정'
];

$db->update($table, $data1,"*");
```

### 다중 Id 갱신

```php
// 아디디 갱신
$data1 = [
    '1'=>[
        'regdate' => date('Y-m-d H-i:s'),
        'title' => '수정111'
    ],
    '2'=>[
        'regdate' => date('Y-m-d H-i:s'),
        'title' => '수정222'
    ]
    
];

$db->update($table, $data1);
```
