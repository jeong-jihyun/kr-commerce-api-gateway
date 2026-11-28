# PRJ-0020 국내 커머스 API 통합 중개 — 모바일 산출물

기준일: 2026-11-27 / 문서 버전: v1.0

## 포함 파일
- `PRJ-0020_UI-설계서_v1.0.docx`
- `PRJ-0020_기능정의서_v1.0.docx`
- `PRJ-0020_API-설계서_v1.0.docx`
- `PRJ-0020_디자인-시스템_v1.0.docx`
- `PRJ-0020_모바일-컨셉-디자인-시안.html`

## 실행
압축 해제 후 `docs/PRJ-0020_모바일-컨셉-디자인-시안.html`을 브라우저에서 엽니다. 별도 패키지 설치가 필요 없습니다.

## 기존 저장소와 연결 관계
- `kr_gateway.server.make_handler` → `GET /v1/orders`, `GET /v1/usage`
- `kr_gateway.gateway.Gateway.orders` → 채널 조회, 인증, 호출 제한, 캐시, 부분 실패, 사용량 집계
- `kr_gateway.adapters.normalize` → 공통 주문 형식 정규화
- `sample/mappings.json` → 채널별 필드 경로·상태 매핑
- `sample/keys.json` → 데모 API 키·분당 호출 한도
- `kr_gateway.cli.demo_fetchers` → 화면 샘플 주문의 출처가 되는 가짜 채널 응답

## 구현 범위 주의
이 HTML은 독립 실행형 프론트엔드 컨셉 시안입니다. 실제 서버 API를 호출하거나 API 키를 저장하지 않습니다. 키 추가·삭제는 브라우저 메모리 내에서만 동작합니다. 실제 플랫폼 인증·연동, 결제·과금, DB 영구 저장, 키 발급·폐기는 현재 저장소에 없습니다.

`sample/mappings.json` 필드명은 추정 예시값입니다. 실제 연동 전 각 플랫폼의 공식 API 문서, 개발자 계정, 권한 및 이용 약관을 확인해야 합니다.
