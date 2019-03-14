#  스탬프팡 API 호출 전 필독! 
* 도메인 : https://stampang.com
* 호출 방식 : POST, GET 둘다 가능
* 스탬프팡 개발자에게 인증받은 상점만 이용 가능합니다. (개발팀에 요청하여 인증키를 받아야 합니다.)
* 하루 호출 횟수 제한이 있습니다.

#  API 종류
| 구분 코드  | 설명 | 호출 주소 |
| ------------- | ------------- | ------------- |
| 001  | 스탬프(포인트) 적립 API | /api/open/save |
| 001  | 스탬프(포인트) 차감 API | /api/open/use |
| 002 | 적립(차감) 내역 API | /api/open/history |
| 003 | 보유 스탬프(포인트) 조회 API | /api/open/balance |


# API 설명

## 001. 적립 / 차감 API

### 1) 호출 파라메타 정의

 | 필드명 | 설명 | 비고 | 필수 여부|
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 'openapi' 고정값 |  | O |
 | type | 적립방식(휴대폰번호 or 고객 고유번호) | 'phone' : 휴대폰번호, 'no' : 고객 고유번호 | O |
 | count | 적립(차감)할 스탬프수(포인트) |  | O |
 | number | 적립(차감)할 휴대폰번호(혹은 고객번호) |  | O |

### 2) 호출 결과 정의
 
 | 필드명 | 설명 | 비고 |
 | ------------- | ------------- | ------------- |
 | result | 적립 성공 여부 | true, false |
 | msg | 결과 메세지 |  "ok", "error" 등 |
 | total_point | 보유 스탬프(포인트) | |


### 3) API 호출 해보기
1. [적립 API 호출 해보기](http://stampang-test.makeshop.co.kr/api/open/save?id=1&device=openapi&auth_code=1117c648c4a5ca29dc2eb61f60e52dbe8&number=01011111111&count=2)
2. [차감 API 호출 해보기](http://stampang-test.makeshop.co.kr/api/open/use?id=1&device=openapi&auth_code=1117c648c4a5ca29dc2eb61f60e52dbe8&number=01011111111&count=2)


## # 002. 적립(차감) 내역 API

### 1) 호출 파라메타 정의

 | 필드명 | 설명 | 비고 | 필수 여부|
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 'openapi' 고정값 |  | O |
 | phone | 조회할 고객 휴대폰 번호 |  ex) 01011111111 | O |
 | page |  페이지번호, 1부터 시작 |  | X |
 | count | 한 페이지에 노출되는 데이터 수 (1~100) | 최대 100개까지만 가능  | X |

### 2) 호출 결과 정의

<table>
	<tr>
		<td colspan="2">필드명</td>
		<td>설명</td>
		<td>비고</td>
	</tr>
	<tr>
		<td colspan="2">result</td>
		<td>적립 성공 여부</td>
		<td>true, false </td>
	</tr>
	<tr>
		 <td colspan="2">msg</td>
		<td>결과 메세지</td>
		<td>"ok', "error" 등</td>
	</tr>
  <tr>
    <td rowspan="7">list<Br/>(Array)</td>
  </tr>
	<tr>
		<td> id </td>
		<td> 고유번호 </td>
		<td> </td>
  </tr>
	<tr>
		<td> login_id </td>
		<td> 적립(차감)한 상점의 login_id </td>
		<td> </td>
  </tr>
  <tr>
		<td> place </td>
		<td> 지점명 </td>
		<td> 지점명이 빈값일 경우 상점명이 리턴됨 </td>
	</tr>
	<tr>
		<td> type  </td>
		<td> 적립/차감 구분값 </td>
		<td> 0: 적립, 1: 차감 </td>
	</tr>
	<tr>
		<td> content </td>
		<td> 내용 </td>
		<td> "적립","차감","양도" 등 </td>
	</tr>
	<tr>
		<td> created_at </td>
		<td> 적립(사용)한 날짜 </td>
		<td> 년-월-일 시간:분:초 </td>
	</tr>
</table>

* result가 false 인 경우 list 자체가 없음

### 3) API 호출 해보기

* [적립(차감) 내역 조회 API 호출 해보기](http://stampang-test.makeshop.co.kr/api/open/history?id=1&device=openapi&auth_code=1117c648c4a5ca29dc2eb61f60e52dbe8&phone=01011111111)



## # 003. 보유 스탬프(포인트) 조회

### 1) 호출 파라메타 정의

 | 필드명 | 설명 | 비고 | 필수 여부|
 | ------------- | ------------- | ------------- | :---: |
 | id | 상점 고유번호 |  | O |
 | auth_code | 인증키 |  개발팀한테 받은 인증키 |  O |
 | device | 'openapi' 고정값 |  | O |
 | phone | 조회할 고객 휴대폰 번호 |  ex) 01011111111 | O |


### 2) 호출 결과 정의
 
 | 필드명 | 설명 | 비고 |
 | ------------- | ------------- | ------------- |
 | result | 적립 성공 여부 | true, false |
 | msg | 결과 메세지 |  "ok', "error" 등 |
 | total_point | 보유 스탬프(포인트) | |


### 3) API 호출 해보기

* "보유 스탬프(포인트) API 호출 해보기":http://stampang-test.makeshop.co.kr/api/open/balance?id=1&device=openapi&auth_code=1117c648c4a5ca29dc2eb61f60e52dbe8&phone=01011111111