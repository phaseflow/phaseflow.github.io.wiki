# SPB GorZrdav API

## Endpoints
### 1. Search Patient

Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/patient/search`](https://gorzdrav.spb.ru/_api/api/v2/patient/search)

Type:<br/>
`GET`

Parameters:
|Name      |Type |Value Type|Value       |Description          |Example|
|---|---|---|---|---|---|
|lpuId     |query|integer   |**required**|ID of Healthcare unit|317|
|lastName  |query|string    |**required**|Patient Last Name    |Иванов|
|firstName |query|string    |**required**|Patient First Name   |Иван|
|MiddleName|query|string    |**required**|Patient Middle Name  |Иванович|
|birthdate |query|datetime  |**required**|Patient Birth Date   |1991-11-11T00:00:00|
|source    |query|string    |optional    |(?) API Call Source  |service-free-schedule:860|
|birthdateValue|query|string|optional    |(?) Birth Date value |11.11.1991|
