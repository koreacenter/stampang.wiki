# 스탬프팡 나,대기 OPEN API
* GraphQL를 사용하였습니다.
* 도메인 : https://wait.stampang.com
* URL :  /gql?id=상점번호&auth_code=인증코드&device=openapi

#  API 종류
| 구분 코드  | 설명 | 쿼리명 |
| :---: | ------------- | ------------- |
| 001  | 대기목록 API | waitingList |


# API 설명

## 001. 대기목록 API
    - 최근 6시간만 조회됩니다.
    - 고객의 휴대폰 번호(phone)으로 필터링 가능합니다.

### 호출 파라메타 정의 (request)

 | 필드명 | 설명 | 비고 | 필수 여부 |
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 디바이스 정보 | 'openapi' 고정값 | O |
 
    
### GraphQL 쿼리 문자열

    query waitingList($phone: String) {
        # 리스트
        list: waitingList(phone_Contains: $phone) {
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