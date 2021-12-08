# 스탬프팡 나,대기 OPEN API
* GraphQL를 사용하였습니다.
* 도메인 : https://wait.stampang.com
* URL :  /gql?id=상점번호&auth_code=인증코드&device=openapi

#  API 종류
| 구분 코드  | 설명 | 쿼리명 | 쿼리타입 |
| :---: | ------------- | ------------- | ------------- |
| 001  | 대기 목록 API | waitingList | query |
| 002  | 대기하기 API | createMemberTicket | mutation |
| 003  | 대기 상태 변경 API | changeStatus | mutation |

# API 설명

## 001. 대기목록 API
    - 최근 6시간만 조회됩니다.
    - 고객의 휴대폰 번호(phone)으로 필터링 가능합니다.
    - 대기 인원수별(people)로 필터링 가능합니다.

### 호출 파라메타 정의 (request)

 | 필드명 | 설명 | 비고 | 필수 여부 |
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 디바이스 정보 | 'openapi' 고정값 | O |
    
### GraphQL 쿼리 문자열

    query waitingList($phone: String, $people: Int) {
        # 리스트
        list: waitingList(phone_Contains: $phone, people: $people) {
            totalCount # 목록 총 개수
            edges {
                node {
                    dbid        # 대기고유번호
                    ticket      # 대기번호
                    phone       # 전화번호
                    people      # 인원
                    optionName  # 옵션값
                    status      # A_0: 대기, A_1: 완료, A_2: 취소
                    seconds     # 경과시간(초)
                    minutes     # 경과시간(분)
                    createdAt   # 발급시간
                }
            }
            totalCount # 총합
        }
    }

### GraphQL 변수
    {"phone": "01012345678"}

### GraphQL 호출 결과
    {
    "data": {
        "list": {
          "totalCount": 1,
          "edges": [
            {
              "node": {
                "dbid": 1004,
                "ticket": 1,
                "phone": "01012345678",
                "people": 2,
                "optionName": "",
                "status": "A_0",
                "seconds": 17617,
                "minutes": 293,
                "createdAt": "2021-03-09T10:41:05.948561"
              }
            }
          ]
        }
      }
    }


## 002. 대기하기 API
    - marketingAgree : 상점 마케팅 동의 여부 (Integer) // 0:미동의, 1:동의
    - people: 대기 인원수 (integer)
    - phone: 고객 휴대폰 번호 (String)

### 호출 파라메타 정의 (request)

 | 필드명 | 설명 | 비고 | 필수 여부 |
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 디바이스 정보 | 'openapi' 고정값 | O |
 
### GraphQL 쿼리 문자열

    mutation ($marketingAgree: Int!, $people: Int!, $phone: String!) {
        createMemberTicket(marketingAgree: $marketingAgree, people: $people, phone: $phone) {
            ticket
            dbid
            waitCount
        }
    }

### GraphQL 변수
    {"marketingAgree": 1, "people": 4, "phone": "01012345678"}

### GraphQL 호출 결과
    {
        "data": {
            "createMemberTicket": {
                "ticket": 1,
                "dbid": 2270,
                "waitCount": 1
            }
        }
    }


## 003. 대기 상태 변경 API
    - dbid: 대기고유번호
    - status: 변경할 상태 (String) // "1":완료, "2": 취소

### 호출 파라메타 정의 (request)

 | 필드명 | 설명 | 비고 | 필수 여부 |
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 디바이스 정보 | 'openapi' 고정값 | O |
    
### GraphQL 쿼리 문자열

    mutation ($dbid: Int!, $status: String!) {
        changeStatus(dbid: $dbid, status: $status) {
            status
        }
    }

### GraphQL 변수
    {"dbid": 2270, "status": 1}

### GraphQL 호출 결과
    {
        "data": {
            "changeStatus": {
                "status": 2
            }
        }
    }