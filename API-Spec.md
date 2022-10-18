# API Spec

## 1. 이슈 목록 조회 API

- 메인 페이지에는 상태에 따라 `할일`, `진행중`, `완료` 세가지 탭이 존재
- 기본 상태는 `할일`이고 탭을 눌렀을 때 상태별 `이슈 목록 API`를 조회

### 1-1. 이슈 목록 조회 API

```http
GET {host}/api/v1/issues?status=TODO
```

### 1-2. Request

- status : `TODO`, `IN_PROGRESS`, `RESOLVED`

> default : `TODO`

### 1-3. Response

```json
# 200 OK
[
  {
    "id": 1,
    "comments": [
      {
        "id": 1,
        "issueId": 1,
        "userId": 1,
        "body": "이것은 댓글입니다",
        "username": "young_jun"
      }
    ],
    "summary": "테스트",
    "description": "설명",
    "userId": 1,
    "type": "TASK",
    "priority": "LOW",
    "status": "TODO",
    "createdAt": "2022-10-19 00:34:42",
    "updatedAt": "2022-06-12 00:34:42"
  }
]
```

- type : `BUG`, `TASK`
- priority : `LOW`, `MEDIUM`, `HIGH``
- status : `TODO`, `IN_PROGRESS`, `RESOLVED`