새로운 데이터를 삽입합니다.

## Raw 쿼리 실행
`insert` 메소드는 데이터를 삽입을 처리합니다.

### Query 직접 입력
직접 SQL 쿼리를 작성하여 입력을 합니다.

```php
$db->execute("INSERT INTO board5 SET title='abcd'");
```
`execute()` 메소드는 입력된 쿼리를 실행합니다.


### 파라미터 쿼리
테이터를 분리하여 삽입을 할 수 있습니다.

예제파일 : insert_02.php
```php
$titleText = "raw 셈플입력입니다...";
$data = [
    'regdate' => date('Y-m-d H:i:s'),
    'title' => htmlspecialchars(strip_tags($titleText))
];

// Raw 쿼리 실행
$db->insert("INSERT INTO board SET regdate=:regdate, title=:title", $data);
```

---

## 쿼리빌더
직접 SQLdㄹ 작성하지 않고 쿼리빌더를 통하여 배열 데이터를 DB에 입력이 가능합니다.

예제파일 : insert_04.php
```php
$builder = $db->table("board5");

// 배열 데이터를 작성합니다.
$titleText = "셈플입력입니다.";
$data = [
    'regdate' => "aaaa",
    'title' => htmlspecialchars(strip_tags($titleText))
];

// 테이터를 삽입합니다.
$query = $builder->insert($data)->getQuery();
echo $query;

$builder->run($data);
```

데이터를 작성할 때에는 입력된 데이터의 키값과 필드명을 일치하여 작성을 합니다.
`insert` 메소드는 입력된 배열의 키값을 이용하여 필드명을 매칭합니다.

### 생성시간
쿼리빌더를 이용하여 데이터를 삽입하는 경우 자동적으로 created_at 필드에 데이터 삽입 날짜를 기록합니다.

동일한 시간으로 updated_at도 같이 기록됩니다.

### 다중처리
입력데이터를 numberic 일반 배열로 묽어서 전송을 하는 경우 여러 데이터를 한번이 입력을 처리할 수 있습니다.

```php
$titleText1 = "첫번째 입력.";
$titleText2 = "두번째 입력.";
$data = [
    ['regdate' => "aaaa",
    'title' => htmlspecialchars(strip_tags($titleText1))],
    ['regdate' => "bbb",
    'title' => htmlspecialchars(strip_tags($titleText2))]
];
```

----

## 테이블 자동생성
입력 데이터의 테이블이 존재하지 않는 경우, 자동으로 테이블을 생성하여 데이터를 입력 처리 할 수 있습니다.

`createAuto()`메소드를 활성화 합니다.

```php
$builder->createAuto()->run($data);
```

데이터 삽입시 테이블이 없는 경우 자동으로 컬럼에 맞게 생성을 합니다.


## 필드 생성
입력되는 데이터와 테이블의 필드가 일치하지 않는 경우 데이터를 삽입이 중단되됩니다.

insert_01.php
```php
$builder->fieldAuto()->run($data);
```

오류시 입력 데이터를 기준으로 자동으로 필드를 추가합니다.
