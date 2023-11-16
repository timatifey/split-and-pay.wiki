# Управление пользователем
##  Cоздание юзера

**POST** /api/user/
```json
{
   "username": "test"
}
```
_response:_ 200
```json
{
   "id": "6553ed8c624de13a7e3af92d"
}
```

## Обновление юзера 

**PUT** /api/user

header: userId:6553ed8c624de13a7e3af92d
```json
{
   "username": "test2"
}
```

_response:_  200
```json
{
   "id": "6553ed8c624de13a7e3af92d"
}
```

# Управление комнатой

## Создание комнаты
**POST** /api/rooms/

header: userId:6553ed8c624de13a7e3af92d
```json
{
   "name":"roomName"
}
```

response:  200
_response:_ 200
```json
{
   "id":123,
   "name": "roomName",
   "createdDate":"2023-11-14T15:22:33.091Z",
   "owner":{
      "id":"6553ed8c624de13a7e3af92d",
      "username":"Плетнев Тимофей",
      "shortName":"ПТ"
   },
   "users":[
      {
         "id":"6553ed8c624de13a7e3af92d",
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      }
   ],
   "receipt":[
   ]
}
```

## Получение комнат

**GET** /api/rooms/

header: userId:6553ed8c624de13a7e3af92d

_response:_ 200
```json
[
   {
      "id":234,
      "name": "roomName",
      "owner":{
         "id": "6553ed8c624de13a7e3af92d",
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      },
      "createdAt":"2023-11-14T15:22:33.091Z"
   },
   {
      "id":123,
      "name": "roomName2",
      "owner":{
         "id":"6553ed8c624de13a7e3af92d",
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      },
      "createdAt":"2023-11-14T15:22:33.091Z"
   }
]
```

## Получение одной комнаты

**GET** /api/rooms/{room_id}

header: userId:6553ed8c624de13a7e3af92d

_response:_ 200
```json
{
   "id":123,
   "name": "roomName",
   "createdDate":"2023-11-14T15:22:33.091Z",
   "owner":{
      "id":"6553ed8c624de13a7e3af92d",
      "username":"Плетнев Тимофей",
      "shortName":"ПТ"
   },
   "users":[
      {
         "id":"6553ed8c624de13a7e3af92d",
         "username":"Плетнев Тимофей",
         "shortName":"ПТ"
      }
   ],
   "receipt":[
      {
         "name":"Пирожок с картошКАМ",
         "id": 0,
         "amount":500.0,
         "users":[
            {
               "id":"6553ed8c248dr16a0e3gU92e",
               "username":"Чернобыльский Ежик",
               "shortName":"ЧЕ"
            }
         ]
      }
   ],
   "totalSum": 200.17
}
```

# Работа с чеком

## Добавление продукта вручную
**POST** api/rooms/{room_id}/addProduct

header: userId:6553ed8c624de13a7e3af92d
```json
{
    "name": "Котлеты по киевски",
    "amount": 200.0
}
```

_response:_ 200
```json
{
    "id": 3,
    "name": "roomName",
    "owner": {
        "id": "6553ed8c624de13a7e3af92d",
        "username": "test",
        "shortName": "T"
    },
    "createdAt": "2023-11-14T22:45:50.516",
    "users": [
        {
            "id": "6553ed8c624de13a7e3af92d",
            "username": "test",
            "shortName": "T"
        }
    ],
    "receipt": [
        {
            "name": "Котлеты по киевски",
            "id": 0,
            "amount": 200.0,
            "users": []
        }
    ],
   "totalSum": 200.17
}
```

_response:_ 403
```json
{
    "message": "Access denied"
}
```

## Присоединиться к комнате
**GET** api/rooms/{room_id}/connect

header: userId:6554cab904fa8275cd461f0a

_response:_ 200
```json
{
    "id": 3,
    "name": "roomName",
    "owner": {
        "id": "6553ed8c624de13a7e3af92d",
        "username": "test",
        "shortName": "T"
    },
    "createdAt": "2023-11-14T22:45:50.516",
    "users": [
        {
            "id": "6553ed8c624de13a7e3af92d",
            "username": "test",
            "shortName": "T"
        },
        {
            "id": "6554cab904fa8275cd461f0a",
            "username": "Енот Полоскун",
            "shortName": "ЕП"
        }
    ],
    "receipt": [
        {
            "name": "Котлеты по киевски",
            "id": 0,
            "amount": 200.0,
            "users": []
        }
    ],
   "totalSum": 200.17
}
```

## Добавление пользователя к продукту
**POST** api/rooms/{room_id}/addUserToProduct

header: userId:6553ed8c624de13a7e3af92d
```json
{
    "productId": 0,
    "userId": "6554cab904fa8275cd461f0a"
}
```
_response:_ 200
```json
{
    "id": 3,
    "name": "roomName",
    "owner": {
        "id": "6553ed8c624de13a7e3af92d",
        "username": "test",
        "shortName": "T"
    },
    "createdAt": "2023-11-14T22:45:50.516",
    "users": [
        {
            "id": "6553ed8c624de13a7e3af92d",
            "username": "test",
            "shortName": "T"
        },
        {
            "id": "6554cab904fa8275cd461f0a",
            "username": "Енот Полоскун",
            "shortName": "ЕП"
        }
    ],
    "receipt": [
        {
            "name": "Котлеты по киевски",
            "id": 0,
            "amount": 200.0,
            "users": [
                {
                    "id": "6554cab904fa8275cd461f0a",
                    "username": "Енот Полоскун",
                    "shortName": "ЕП"
                }
            ]
        }
    ],
   "totalSum": 200.17
}
```

_response:_ 404
```json
{
    "message": "User with id 6554cbe77f4c1c781b9e5e44 was not found."
}
```

## Удаление пользователя из продукта
**DELETE** /api/rooms/{roomId}/deleteUserFromProduct

header: userId:6553ed8c624de13a7e3af92d
```json
{
    "productId": 0,
    "userId": "6554cab904fa8275cd461f0a"
}
```
_response:_ 200
```json
{
    "id": 3,
    "name": "roomName",
    "owner": {
        "id": "6553ed8c624de13a7e3af92d",
        "username": "test",
        "shortName": "T"
    },
    "createdAt": "2023-11-14T22:45:50.516",
    "users": [
        {
            "id": "6553ed8c624de13a7e3af92d",
            "username": "test",
            "shortName": "T"
        },
        {
            "id": "6554cab904fa8275cd461f0a",
            "username": "Енот Полоскун",
            "shortName": "ЕП"
        }
    ],
    "receipt": [
        {
            "name": "Котлеты по киевски",
            "id": 0,
            "amount": 200.0,
            "users": []
        }
    ],
   "totalSum": 200.17
}
```

_response:_ 404
```json
{
    "message": "User with id 6554cbe77f4c1c781b9e5e44 was not found."
}
```

## Добавить чек
**POST** /api/{roomId}/addProductFromCheck

header: userId:6553ed8c624de13a7e3af92d
```json
{
    "checkData": "fn=9280440300770583&fd=33110&fp=4138469556&n=1&t=20210217T2028&qr=0"
}
```

_response:_ 200
```json
{
    "id": 3,
    "name": "roomName",
    "owner": {
        "id": "6553ed8c624de13a7e3af92d",
        "username": "test",
        "shortName": "T"
    },
    "createdAt": "2023-11-14T22:45:50.516",
    "users": [
        {
            "id": "6553ed8c624de13a7e3af92d",
            "username": "test",
            "shortName": "T"
        },
        {
            "id": "6554cab904fa8275cd461f0a",
            "username": "Енот Полоскун",
            "shortName": "ЕП"
        }
    ],
    "receipt": [
        {
            "name": "Котлеты по киевски",
            "amount": 200.0,
            "id": 0,
            "users": [
                {
                    "id": "6554cab904fa8275cd461f0a",
                    "username": "Енот Полоскун",
                    "shortName": "ЕП"
                }
            ]
        },
        {
            "name": "*БОЛ.КРУЖ.Мол.ул/паст.2,5% 1980г",
            "id": 2,
            "amount": 104.99,
            "users": []
        }
    ],
   "totalSum": 200.17
}
```

## Получить сумму по продуктам

**GET** /api/rooms/{roomId}/totalSumForUser

header: userId:6553ed8c624de13a7e3af92d

_response:_ 200
```json
{
    "userId": "6555fdf106fdf7753ebaa443",
    "total": 101.0,
    "perProduct": [
        {
            "id": 0,
            "name": "Пиво",
            "sum": 100.0
        },
        {
            "id": 1,
            "name": "Meat",
            "sum": 1.0
        }
    ]
}
```

# Misc

## Генерация случайного имени

**GET** /api/misc/randomName

_response:_ 200
```json
{
   "username":"Пьяный Дровосек"
}
```

