# 해무 백엔드 서버 개발 문서
## Docs
- [API]()

# 📌 API 문서

## 1. 개요
- 서비스명: MyProject API
- 작성일: YYYY-MM-DD
- 작성자: 팀명/작성자
- 설명: 이 문서는 MyProject의 REST API 명세를 정의합니다.

---

## 2. 공통 규칙
- Base URL: `https://api.example.com/v1`
- Request/Response: JSON
- 인증 방식: JWT Bearer Token
- 에러 응답 포맷:
```json
{
  "status": 400,
  "code": "U4001",
  "message": "잘못된 요청입니다."
}


## Convention
- [Branch](https://github.com/Den-s-Tango/Haemoo-API-Server/wiki/Branch-Convention)
- [Commit](https://github.com/Den-s-Tango/Haemoo-API-Server/wiki/Commit-Convention)
- [Code](https://github.com/Den-s-Tango/Haemoo-API-Server/wiki/Code-Convention)