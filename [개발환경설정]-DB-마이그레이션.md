# 요약
## 버전관리
* `migration` 테이블에서 관리
* 적용이 완료된 마이그레이션 파일이 수정 될 시 오류 발생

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
