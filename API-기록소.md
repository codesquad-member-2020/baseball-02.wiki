## 팀 목록 조회 API

플레이 가능한 팀 목록을 조회합니다.

### Request

{amazon-test.com:8080}/teams

### Response

  <details>
  <summary>API 반환 값 보기</summary>
  <div markdown="1">

  ```json=
[
    {
        "id": 1,
        "name": "Backend",
        "lastBatter": 1
    },
    {
        "id": 2,
        "name": "Frontend",
        "lastBatter": 1
    },
    {
        "id": 3,
        "name": "iOS",
        "lastBatter": 1
    },
    {
        "id": 4,
        "name": "master",
        "lastBatter": 1
    }
]
  ```

  </div>
  </details>