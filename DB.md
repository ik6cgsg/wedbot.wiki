# Users

|ключ|тип|описание|
|-|-|-|
|id|int|уникальный индекс - primary key|
|chat_id|long?|уникальный идентификатор чата бота с пользователем, генерируемый Telegram'ом|
|username|string?|публичный Telegram username пользователя, доступный через @|
|phone|string?|вручную указанный (либо взятый после request_contact) номер в простом числовом формате (79999999999)|
|real_name|string?|вручную указанное настоящее имя пользователя, либо взятое из Telegram User.first_name|
|nik_name|string?|вручную указанное прозвище пользователя либо null|
|sex|enum|пол, один из { MALE, FEMALE, NE_BYLO }|
|status|enum|статус посещения мероприятия, один из { ACCEPT, REJECT, NOT_SURE }|
|role|enum|роль пользователя, одна из { ADMIN, DEFAULT }|

# InviteEvents

|ключ|тип|описание|
|-|-|-|
|id|int|уникальный индекс - primary key|
|init_chat_id|long|уникальный идентификатор чата бота с **инициатором приглашения**|
|inv_chat_id|long|уникальный идентификатор чата бота с **приглашенным**|
|inv_username|string?|tg-username приглашенного|
|inv_real_name|string?|реальное имя приглашенного|
|user_confirmed|bool?|флаг подтверждения приглашения самим приглашенным|
|admin_confirmed|bool?|флаг подтверждения приглашения администрацией|
|is_completed|bool|флаг завершенности заявки|

# Общая итоговая схема

![](https://img.plantuml.biz/plantuml/png/dLJHQjim57tNLrpoaYPhs3eeZ3xLTTNEcsCNrIxaoPX48wAs76mbh9G-T8D1wLVi3xQtmjY-mVwZIR9ZAssNZVb17DzxZcIT8_cm474kbcc2q9pDA4nPFaqewXUNZ2_YF4uXOPoAgmM5B1Vp327AbocSYrWi2xW61FAnR1kV1HeI_0xRDVJy83eF2GPqquZenxLYRBbOWnFSGWz7HnFNR-aaIoXSrmiSZnrFesDyOeLk83ce3-NNwdDrL_uiVrMtrQVo0NRa-AtyNlue7welrVr0VQrWuWfwOK7peWTn0Kk5zBmlWCtW01mlmAUOm1bnnXQPm7iy0IiCVCUp2HvZJ-rcD9B34ARpM4HQTEISIXrueUlgZfgLnocLhGkBs6yjilDwVt_G4HRpZ9lTlJsZcTCuYRRAERlSJYYakLtlpM3j5FGRN_ig48DV9_W7IHFT8qsk4dbUqG13SDEPx_0L4nIlv7kT0TNmFqDWd8deQHBDkhiDP_Klb6sfTQojwUosyKVJZ7zWUKhrahxlOiipAF4iPVml75P8Ghf8gDWWh5r-PMn1sbkVvE5ef6xM0Gpb4J1hEc1Lri3eg8ibwofDcL4THIRhlSQnNdr79CMq-gNXwOPgRQ8fwwpTeBPERdBRCaA7bC_at-Wt)

<details>
<summary>PlantUML code</summary>

```plantuml
@startuml

hide circle
'skinparam linetype ortho

enum Status { 
    ACCEPT
    REJECT
    NOT_SURE 
}
enum Sex { 
    MALE
    FEMALE
    NE_BYLO 
}
enum Role {
    ADMIN
    DEFAULT
}

entity "Users" as users {
  + id : INTEGER PRIMARY KEY AUTOINCREMENT
  --
  * chat_id : BIGINT NULL
  * username : VARCHAR(255) NULL
  * phone : VARCHAR(11) NULL
  * real_name : VARCHAR(255) NULL
  * nik_name : VARCHAR(255) NULL
  * sex : VARCHAR(8) DEFAULT 'NE_BYLO' NOT NULL
  * status : VARCHAR(8) DEFAULT 'NOT_SURE' NOT NULL
  * role : VARCHAR(8) DEFAULT 'DEFAULT' NOT NULL
}

entity "InviteEvents" as events {
  + id : INTEGER PRIMARY KEY AUTOINCREMENT
  --
  * init_chat_id : BIGINT NOT NULL,
  * inv_chat_id : BIGINT NOT NULL,
  * inv_username : VARCHAR(255) NULL,
  * inv_real_name : VARCHAR(255) NULL,
  * user_confirmed : BOOLEAN NULL,
  * admin_confirmed : BOOLEAN NULL,
  * is_completed : BOOLEAN DEFAULT 0 NOT NULL,
}

users *-- Sex: *sex
users *-- Status: *status
users *-- Role: *role

events o-- "chat_id" users: *init_chat_id/inv_chat_id
events o-- "username" users: *inv_username
events o-- "real_name" users: *inv_real_name

@enduml
```
</details>