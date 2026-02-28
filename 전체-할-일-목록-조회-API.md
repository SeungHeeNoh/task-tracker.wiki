# 전체 할 일 목록 조회

할 일 목록을 조회하는 API입니다.

### [기본 정보]
| 항목 | 내용 |
| :--- | :--- |
| **URL** | `/api/v1/tasks` |
| **HTTP Method** | `GET` |
| **요청 Content-Type** | `application/json` |
| **응답 Content-Type** | `application/json; charset=utf-8` |

---

### [Request]

#### HEADER
| 파라미터명 | 타입 | 필수여부 | 설명 |
| :--- | :---: | :---: | :--- |
| `X-Access-Token` | String | O | 인증 토큰 |

#### BODY
| 파라미터명 | 타입 | 필수여부 | 설명 |
| :--- | :---: | :---: | :--- |
| `viewMode` | String | O | daily, weekly, monthly |

---

### [Response]

| 파라미터명 | 타입 | 필수여부 | 설명 |
| :--- | :---: | :---: | :--- |
| **status** | String | O | SC, FA 반환 |
| **message** | String | O | 결과 메시지 |
| **data** | json | X | FA이면 data값 없음 |
| ↳ `taskId` | Long | O | |
| ↳ `title` | String | O | |
| ↳ `duedate` | String | O | ISO 8601 (YYYY-MM-DD) |
| ↳ `taskStatus` | String | O | CREATED, COMPLETED, UNCOMPLETED |
| ↳ `creator` | String | O | |
| ↳ `modifier` | String | O | |

---

### [Response Example]
```json
{
  "status": "SC",
  "message": "Success",
  "data": [
    {
      "taskId": 1,
      "title": "할 일 예시",
      "duedate": "2024-03-21",
      "taskStatus": "CREATED",
      "creator": "admin",
      "modifier": "admin"
    }
  ]
}