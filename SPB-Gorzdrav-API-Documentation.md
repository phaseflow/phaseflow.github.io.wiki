# SPB GorZrdav API

## Endpoints
### Service Free Schedule Description
Url:<br/>
[`https://gorzdrav.spb.ru/api/ContentIndex/ServiceInfo/service-free-schedule/description`](https://gorzdrav.spb.ru/api/ContentIndex/ServiceInfo/service-free-schedule/description)

Type:<br/>
`GET`

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "success": true,
  "content": "<p>Вы можете записаться на прием к врачу в медицинские организации...\r\n</p>",
  "title": "description",
  "imageUrl": "/Content/default.png",
  "childNodes": [],
  "isOpen": false
}
```

</details>

***

### City Districts
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/shared/districts`](https://gorzdrav.spb.ru/_api/api/v2/shared/districts)

Type:<br/>
`GET`

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "id": "1",
      "name": "Адмиралтейский",
      "okato": 40262
    },
    {
      "id": "16",
      "name": "Пушкинский",
      "okato": 40294
    }
  ],
  "success": true,
  "errorCode": 0,
  "message": null,
  "stackTrace": null
}
```

</details>

***

### District Medical Units
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/shared/district/{districtId}/lpus`](https://gorzdrav.spb.ru/_api/api/v2/shared/district/{districtId}/lpus)

Type:<br/>
`GET`

Parameters:
|Name      |Type|Value Type|Value       |Description            |Example|
|---|---|---|---|---|---|
|districtId|url |integer   |**required**|ID of a district (0-18)|16|

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "covidVaccinationTicketCount": null,
      "covidVaccinationTicketReceiveTime": null,
      "id": 31,
      "description": "Виста-Мед",
      "district": 16,
      "districtId": 16,
      "districtName": "Пушкинский",
      "isActive": true,
      "lpuFullName": "Поликлиническое отделение №66, Санкт-Петербургское государственное бюджетное учреждение здравоохранения \"Городская поликлиника №60 Пушкинского района\"",
      "lpuShortName": "ПО №66, СПб ГБУЗ \"Городская поликлиника №60 Пушкинского района\"",
      "lpuType": "Поликлиника взрослая",
      "oid": null,
      "partOf": 1,
      "headOrganization": "99db13a5-3e66-43df-83cc-3d9b36e4fff2",
      "organization": "e8fa4bbc-c1dc-4e68-956c-ff4dd558b6b7",
      "address": "196601, Санкт-Петербург, г. Пушкин, ул. Московская, д. 15",
      "phone": "(812) 573-99-16",
      "email": "p60@zdrav.spb.ru",
      "longitude": "30.401756",
      "latitide": "59.720894",
      "covidVaccination": true,
      "inDepthExamination": true
    },
  ],
  "success": true,
  "errorCode": 0,
  "message": null,
  "stackTrace": null
}
```
</details>

***

### Specialties

Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/specialties`](https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/specialties)

Type:<br/>
`GET`

Parameters:
|Name      |Type|Value Type|Value       |Description            |Example|
|---|---|---|---|---|---|
|lpuId|url |integer   |**required**|ID of a healthcare unit|31|

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "id": "6",
      "ferId": "55",
      "name": "Вакцинация от COVID-19",
      "countFreeParticipant": 2224,
      "countFreeTicket": 10,
      "lastDate": "2022-02-13T00:00:00",
      "nearestDate": "2022-01-22T00:00:00"
    },
    {
      "id": "89",
      "ferId": "30",
      "name": "Хирург",
      "countFreeParticipant": 0,
      "countFreeTicket": 0,
      "lastDate": "2022-01-27T00:00:00",
      "nearestDate": "2022-01-24T00:00:00"
    }
  ],
  "success": true,
  "errorCode": 0,
  "message": null,
  "stackTrace": null
}
```
</details>

***

### Search Patient
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/patient/search`](https://gorzdrav.spb.ru/_api/api/v2/patient/search)

Type:<br/>
`GET`

Parameters:
|Name      |Type |Value Type|Value       |Description          |Example|
|---|---|---|---|---|---|
|lpuId     |query|integer   |**required**|ID of a healthcare unit|317|
|lastName  |query|string    |**required**|Patient Last Name    |Иванов|
|firstName |query|string    |**required**|Patient First Name   |Иван|
|MiddleName|query|string    |**required**|Patient Middle Name  |Иванович|
|birthdate |query|datetime  |**required**|Patient Birth Date   |1991-11-11T00:00:00|
|source    |query|string    |optional    |(?) API Call Source  |service-free-schedule:860|
|birthdateValue|query|string|optional    |(?) Birth Date value |11.11.1991|
