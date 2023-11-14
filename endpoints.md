# создание юзера

POST /api/user/
```json
{
   "username": "test"
}
```

# обновление юзера 

PUT /api/user/
```json
{
   "username": "test"
}
```

response:  200
```json
{
   "id": 123
}
```

response: 400

# создание комнаты
POST /api/rooms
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

# получение комнат

GET /api/rooms
header: 123

```json
[
   {
      "id":234,
      "owner":{
         "id":123,
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      },
      "createdDate":"2023-11-14T15:22:33.091Z"
   },
   {
      "id":123,
      "createdDate":"2023-11-14T15:22:33.091Z"
   }
]
```

# получение одной комнаты

GET /api/rooms/{room_id}
header: 123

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
            "username":"Плетнев Тимофей",
            "shortName":"ПТ"
         }
      ]
   ]
}
```

