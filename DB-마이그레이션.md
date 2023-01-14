# 요약
## 버전관리
`migration` 테이블에서 관리
실행이 완료된 스크립트가 수정 될 시 오류 발생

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

# 상세 설명
## 마이그레이션 툴



