#  Cоздание юзера

**POST** /api/user/
```json
{
   "username": "test"
}
```
_response:_ 200
```json
{
   "id": 123
}
```

# Обновление юзера 

**PUT** /api/user/
```json
{
   "username": "test2"
}
```

_response:_  200
```json
{
   "id": 123
}
```

# Создание комнаты
**POST** /api/rooms
header: 123
```json
{
   "name":"roomName"
}
```

response:  200
```json
{
   "id":234
}
```

# Получение комнат

**GET** /api/rooms
header: 123

_response:_ 200
```json
[
   {
      "id":234,
      "owner":{
         "id":123,
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      },
      "createdAt":"2023-11-14T15:22:33.091Z"
   },
   {
      "id":123,
      "owner":{
         "id":123,
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      },
      "createdAt":"2023-11-14T15:22:33.091Z"
   }
]
```

# Получение одной комнаты

**GET** /api/rooms/{room_id}
header: 123

_response:_ 200
```json
{
   "id":123,
   "createdDate":"2023-11-14T15:22:33.091Z",
   "owner":{
      "id":123,
      "username":"Плетнев Тимофей",
      "shortName":"ПТ"
   },
   "users":[
      {
         "id":123,
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      }
   ],
   "check":[
      "name":"",
      "amount":"",
      "users":[
         {
            "username":"Чернобыльский Ежик",
            "shortName":"ЧЕ"
         }
      ]
   ]
}
```
# Генерация случайного имени

**GET** /api/misc/randomName

_response:_ 200
```json
{
   "username":"Пьяный Дровосек"
}
```

