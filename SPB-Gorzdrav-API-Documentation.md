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

### Doctors
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/speciality/{specialtyId}/doctors`](https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/speciality/{specialtyId}/doctors)

Type:<br/>
`GET`

Parameters:
|Name       |Type|Value Type|Value       |Description            |Example|
|---|---|---|---|---|---|
|lpuId      |url |integer   |**required**|ID of a healthcare unit|31|
|specialtyId|url |integer   |**required**|ID of a doctor         |6|

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "ariaNumber": null,
      "ariaType": null,
      "comment": null,
      "freeParticipantCount": 4,
      "freeTicketCount": 4,
      "id": "35",
      "lastDate": "2022-01-28T09:05:00",
      "name": "Гниппа Юлия Геннадьевна (дежурный врач)",
      "nearestDate": "2022-01-26T09:35:00"
    },
	{
      "ariaNumber": "1",
      "ariaType": null,
      "comment": "Учеба, повышение квалификации",
      "freeParticipantCount": 0,
      "freeTicketCount": 0,
      "id": "734",
      "lastDate": "2022-01-28T00:00:00",
      "name": "Соловьева Татьяна Семеновна",
      "nearestDate": "2022-01-24T00:00:00"
    },
    {
      "ariaNumber": "8",
      "ariaType": null,
      "comment": "Командировки служебные",
      "freeParticipantCount": 0,
      "freeTicketCount": 0,
      "id": "738",
      "lastDate": "2022-01-28T00:00:00",
      "name": "Моружко Андрей Владимирович",
      "nearestDate": "2022-01-24T00:00:00"
    },
    {
      "ariaNumber": "II терапевтическое отделение",
      "ariaType": null,
      "comment": "Учеба, повышение квалификации",
      "freeParticipantCount": 0,
      "freeTicketCount": 0,
      "id": "745",
      "lastDate": "2022-01-27T00:00:00",
      "name": "Бурлака Валентина Николаевна",
      "nearestDate": "2022-01-24T00:00:00"
    },
    {
      "ariaNumber": "Специалисты",
      "ariaType": null,
      "comment": "",
      "freeParticipantCount": 0,
      "freeTicketCount": 0,
      "id": "969",
      "lastDate": "2022-01-28T00:00:00",
      "name": "Кольц Александр Васильевич",
      "nearestDate": "2022-01-24T00:00:00"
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

### Timetable

Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/doctor/{doctorId}/timetable`](https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/doctor/{doctorId}/timetable)

Type:<br/>
`GET`

Parameters:
|Name       |Type|Value Type|Value       |Description            |Example|
|---|---|---|---|---|---|
|lpuId      |url |integer   |**required**|ID of a healthcare unit|317|
|doctorId   |url |integer   |**required**|ID of a doctor         |35|

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "appointments": [],
      "denyCause": "Свободен",
      "recordableDay": true,
      "visitStart": "2022-01-25T14:35:00",
      "visitEnd": "2022-01-25T19:50:00"
    },
    {
      "appointments": [
        {
          "id": "1740996",
          "visitStart": "2022-01-26T09:35:00",
          "visitEnd": "2022-01-26T09:50:00",
          "address": null,
          "number": null,
          "room": "132"
        },
        {
          "id": "1740988",
          "visitStart": "2022-01-26T11:35:00",
          "visitEnd": "2022-01-26T11:50:00",
          "address": null,
          "number": null,
          "room": "132"
        },
        {
          "id": "1740984",
          "visitStart": "2022-01-26T12:35:00",
          "visitEnd": "2022-01-26T12:50:00",
          "address": null,
          "number": null,
          "room": "132"
        }
      ],
      "denyCause": "Свободен",
      "recordableDay": true,
      "visitStart": "2022-01-26T08:05:00",
      "visitEnd": "2022-01-26T13:20:00"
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

### Appointments
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/doctor/{doctorId}/appointments`](https://gorzdrav.spb.ru/_api/api/v2/schedule/lpu/{lpuId}/doctor/{doctorId}/appointments)

Type:<br/>
`GET`

Parameters:
|Name       |Type|Value Type|Value       |Description            |Example|
|---|---|---|---|---|---|
|lpuId      |url |integer   |**required**|ID of a healthcare unit|317|
|doctorId   |url |integer   |**required**|ID of a doctor         |35|

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "id": "1740984",
      "visitStart": "2022-01-26T12:35:00",
      "visitEnd": "2022-01-26T12:50:00",
      "address": null,
      "number": null,
      "room": "132"
    },
    {
      "id": "1741042",
      "visitStart": "2022-01-28T09:05:00",
      "visitEnd": "2022-01-28T09:20:00",
      "address": null,
      "number": null,
      "room": "132"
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

### Find a patient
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

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": "124567",
  "success": true,
  "errorCode": 0,
  "message": null,
  "stackTrace": null
}
```
</details>

***

### Create an appointment
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/appointment/create`](https://gorzdrav.spb.ru/_api/api/v2/appointment/create)

Type:<br/>
(?) `POST`

Parameters:
**`TBD`**

Response:
**`TBD`**

***

### Find an appointment

### Patient's Appointments
Url:<br/>
[`https://gorzdrav.spb.ru/_api/api/v2/appointments?lpuId={lpuId}&patientId={patientId}`](https://gorzdrav.spb.ru/_api/api/v2/appointments?lpuId={lpuId}&patientId={patientId})

Type:<br/>
`GET`

Parameters:
|Name     |Type |Value Type|Value       |Description            |Example|
|---|---|---|---|---|---|
|lpuId    |query|integer   |**required**|ID of a healthcare unit|317    |
|patientId|query|integer   |**required**|Patient Medical Card   |123456 |

<details>
<summary>Response (JSON)</summary>

``` JSON 
{
  "result": [
    {
      "appointmentId": "1234567",
      "dateCreatedAppointment": "2022-01-21T14:35:36",
      "doctorBringReferal": null,
      "doctorRendingConsultation": {
        "ariaNumber": null,
        "ariaType": null,
        "comment": null,
        "freeParticipantCount": 0,
        "freeTicketCount": 0,
        "id": "40",
        "lastDate": null,
        "name": "Иванов Иван Иванович",
        "nearestDate": null
      },
      "isAppointmentByReferral": false,
      "lpuAddress": "197183, Санкт-Петербург, ул. Школьная, д. 33, лит. А",
      "lpuFullName": "Взрослое отделение, Санкт-Петербургское государственное бюджетное учреждение здравоохранения \"Стоматологическая поликлиника №19\" Пушкинского района",
      "lpuId": "317",
      "lpuPhone": "(812) 417-34-18",
      "lpuShortName": "Взрослое отделение, СПб ГБУЗ \"Стоматологическая поликлиника №19\" Пушкинского района",
      "patientId": "123456",
      "referralId": null,
      "specialityBringReferal": null,
      "specialityRendingConsultation": {
        "id": "2145",
        "ferId": "178",
        "name": "Стоматология",
        "countFreeParticipant": 0,
        "countFreeTicket": 0,
        "lastDate": null,
        "nearestDate": null
      },
      "visitStart": "2022-01-22T11:00:00"
    }
  ],
  "success": true,
  "errorCode": 0,
  "message": null,
  "stackTrace": null
}
```
</details>