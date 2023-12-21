# 회사
## 회사 추가
회사를 추가한다.

### URL
`POST /companies`

### Request Body
|Parameter|Type|Description|
|------|---|---|
|name|string|회사 이름|
|series|string|투자 단계|
|region|string|지역|

## 회사 조회
특정 회사를 조회한다.

### URL
`GET /companies/{id}`

### Request Parameter
|Parameter|Type|Description|
|------|---|---|
|id|long|회사 ID|

### Response Body
|Parameter|Type|Description|
|------|---|---|
|id|long|회사 ID|
|name|string|회사 이름|
|series|string|투자 단계|
|region|string|지역|

## 모든 회사 조회
등록된 모든 회사 정보를 조회한다.

### URL
`GET /companies`

### Response Body
|Parameter|Type|Description|
|------|---|---|
|id|long|회사 ID|
|name|string|회사 이름|
|series|string|투자 단계|
|region|string|지역|


# 지원서
## 지원서 추가
지원서를 추가한다.

### URL
`POST /jobs`

### Request Body
|Parameter|Type|Description|
|------|---|---|
|companyId|long|지원 회사 ID|
|position|string|지원 포지션|