# 핵심 설명
## 버전관리
* `migration` 테이블에서 관리
* 적용이 완료된 마이그레이션 파일이 수정 될 시 오류 발생
* 프로덕션에 반영될 파일은 **src/sqls/prod**에 생성
* 테스트용 데이터는 **src/sqls/dev**에 생성

<br>

## 명령어
* 마이그레이션 clean
```
npm run migrate:clean
```
* 마이그레이션 init prod - 프로덕션에 반영되는 마이그레이션 파일
```
npm run migrate:init:prod
```
* 마이그레이션 init dev - 프로덕션에 반영되는 마이그레이션 파일 + 개발 테스트 데이터
```
npm run migrate:init:dev
```

<br><br>

# 상세 설명
## 마이그레이션 툴
* 직접 스크립트를 만들어서 사용 중
* 파일: `src/sqls/index.mjs`

<br>

## 폴더 구조
```
MDGROUND3
  ├── ...
  ├── src
  |    ├── ...
  |    ├── sqls
  |    |    ├── config 
  |    |    ├── dev
  |    |    ├── prod
  |    |    └── index.mjs
  |    └── ...
  └── ...
```

### config
* 마이그레이션 실행시 가장 먼저 실행되어야 하는 스크립트를 저장하는 폴더
* 현재 **migration** 테이블을 생성하기 위한 **0_0_1-CREATE_MIGRATION_TABLE.sql** 파일만 하드코딩 되어 사용 중

### dev
* 개발용 테스트 데이터를 조작하는 파일이 위치
* 프로덕션에서는 마이그레이션 되지 않는다.

### prod
* DB 스키마를 조작하는 파일이 주로 위치
* 프로덕션까지 반영되어야 하는 데이터의 경우 해당 폴더에 생성한다.
* 프로덕션에서 마이그레이션 된다.

<br>

## 마이그레이션 버전관리
* 파일명은 아래와 같이 구성한다.
* `연월_이슈번호_시퀀스-쿼리이름.sql`
* 파일명과 내용이 **migration**에서 관리되어, 마이그레이션 된 파일이 수정된 경우 다음 마이그레이션에서 에러하므로 주의

### 예시
**prod** 폴더에 아래와 같은 파일들이 있다.
```
2210_1_1-CREATE_TABLE_tree.sql
2211_23_1-DROP_INDEX_tree_user_parent_IDX.sql
2211_23_2-CREATE_INDEX_tree_path_IDX.sql
```

* 연월은 YYMM 으로 작성
* 이슈번호를 통해 먼저 파일들을 그룹핑한다.
* 시퀀스는 1부터 올라가며 차례대로 마이그레이션 된다.

<br>

**dev** 폴더에 아래와 같은 파일이 있다.
```
2210_1_101-INSERT_TREE_TABLE.sql
```

* 위 prod의 **2210_1_1-CREATE_TABLE_tree.sql**와 같은 이슈의 테스트 데이터 이다.
* 이슈번호까지는 동일하게 구성하되, 시퀀스는 101부터 순차적으로 올라간다.