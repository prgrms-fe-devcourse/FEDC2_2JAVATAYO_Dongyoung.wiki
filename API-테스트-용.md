# User

<details>
<summary>유현gmail (= fullName)</summary>

- 계정
  ```
  email: "puh0128@gmail.com"
  password: "1234"
  ```

- 토큰 (언제까지 유효할지 모름)
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7Il9pZCI6IjYyYTBjODlhYzg4MmJmM2EyODdmOTAyNCIsImVtYWlsIjoicHVoMDEyOEBnbWFpbC5jb20ifSwiaWF0IjoxNjU1MTAyNjY5fQ.11gJU-ZwIMcdV8YWlwbgHxLQCFmk5u6hAThVUesvoWM
```

- image (프로필 이미지)
  
  <img src="https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png" width="20%"/>

- coverImage (커버 이미지)

  <img src="https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg" width="20%"/>

- User
  ```
  {
    "role": "Regular",
    "emailVerified": false,
    "banned": false,
    "isOnline": false,
    "posts": [],
    "likes": [
      "62a62a42c882bf3a287f9c99"
    ],
    "comments": [],
    "followers": [],
    "following": [],
    "notifications": [],
    "messages": [],
    "_id": "62a0cf0bc882bf3a287f907c",
    "fullName": "유현naver",
    "email": "puh0128@naver.com",
    "createdAt": "2022-06-08T16:32:11.434Z",
    "updatedAt": "2022-06-12T18:29:22.721Z",
    "__v": 0,
    "username": "유현naver",
    "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
    "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
    "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
    "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
  }
  ```
</details>

<details>
<summary>유현naver(= fullName)</summary>

- 계정
  ```
  email: "puh0128@naver.com"
  password: "1234"
  ```

- 토큰 (언제까지 유효할지 모름.)
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyIjp7Il9pZCI6IjYyYTBjZjBiYzg4MmJmM2EyODdmOTA3YyIsImVtYWlsIjoicHVoMDEyOEBuYXZlci5jb20ifSwiaWF0IjoxNjU1MTAyNTI0fQ.o2iF8fTZ39gbg8pV9-5uSG2DhQmBXLgjYfcUscQgk1o
```

- image (프로필 이미지)
  
  <img src="https://res.cloudinary.com/learnprogrammers/image/upload/v1655057923/user/3048881e-e044-4797-9f01-02377a186055.jpg" width="20%"/>

- coverImage (커버 이미지) 없음

- User
  ```
  {
    "role": "Regular",
    "emailVerified": false,
    "banned": false,
    "isOnline": false,
    "posts": [],
    "likes": [
      "62a62a42c882bf3a287f9c99"
    ],
    "comments": [],
    "followers": [],
    "following": [],
    "notifications": [],
    "messages": [],
    "_id": "62a0cf0bc882bf3a287f907c",
    "fullName": "유현naver",
    "email": "puh0128@naver.com",
    "createdAt": "2022-06-08T16:32:11.434Z",
    "updatedAt": "2022-06-12T18:29:22.721Z",
    "__v": 0,
    "username": "유현naver",
    "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
    "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
    "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
    "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
  }
  ```
</details>

<br />

# Channel

|채널명|_id|
|-|-|
|front|62a55d95c882bf3a287f9618|
|back|62a55de1c882bf3a287f961c|
|ios|62a55eb0c882bf3a287f9623|
|android|62a5b760c882bf3a287f9687|
|ai|62a6d99777ad437a6b8f362c|
|designer|62a5b766c882bf3a287f968b|
|guitar|62a5b76ac882bf3a287f968f|

<br />

# Post
## front

|채널|post id|title|
|-|-|-|
|front|62a628f9c882bf3a287f9c3b|프론트 0명타요|
|front|62a628fdc882bf3a287f9c41|프론트 1명타요|
|front|62a628ffc882bf3a287f9c47|프론트 2명타요|
|front|62a62902c882bf3a287f9c4d|프론트 3명타요|
|front|62a62904c882bf3a287f9c53|프론트 4명타요|

<details>
  <summary>Response data</summary>

  ```
  [
    {
      "likes": [],
      "comments": [],
      "_id": "62a62904c882bf3a287f9c53",
      "title": "프론트 4명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a628f9c882bf3a287f9c3b",
          "62a628fdc882bf3a287f9c41",
          "62a628ffc882bf3a287f9c47",
          "62a62902c882bf3a287f9c4d",
          "62a62904c882bf3a287f9c53"
        ],
        "_id": "62a55d95c882bf3a287f9618",
        "name": "front",
        "description": "front",
        "createdAt": "2022-06-12T03:29:25.703Z",
        "updatedAt": "2022-06-12T17:57:24.735Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0c89ac882bf3a287f9024",
        "fullName": "유현gmail",
        "email": "puh0128@gmail.com",
        "createdAt": "2022-06-08T16:04:42.471Z",
        "updatedAt": "2022-06-12T18:18:44.325Z",
        "__v": 0,
        "username": "유현gmail",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655057923/user/3048881e-e044-4797-9f01-02377a186055.jpg",
        "imagePublicId": "user/3048881e-e044-4797-9f01-02377a186055"
      },
      "createdAt": "2022-06-12T17:57:24.730Z",
      "updatedAt": "2022-06-12T17:57:24.730Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a62902c882bf3a287f9c4d",
      "title": "프론트 3명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a628f9c882bf3a287f9c3b",
          "62a628fdc882bf3a287f9c41",
          "62a628ffc882bf3a287f9c47",
          "62a62902c882bf3a287f9c4d",
          "62a62904c882bf3a287f9c53"
        ],
        "_id": "62a55d95c882bf3a287f9618",
        "name": "front",
        "description": "front",
        "createdAt": "2022-06-12T03:29:25.703Z",
        "updatedAt": "2022-06-12T17:57:24.735Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0c89ac882bf3a287f9024",
        "fullName": "유현gmail",
        "email": "puh0128@gmail.com",
        "createdAt": "2022-06-08T16:04:42.471Z",
        "updatedAt": "2022-06-12T18:18:44.325Z",
        "__v": 0,
        "username": "유현gmail",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655057923/user/3048881e-e044-4797-9f01-02377a186055.jpg",
        "imagePublicId": "user/3048881e-e044-4797-9f01-02377a186055"
      },
      "createdAt": "2022-06-12T17:57:22.174Z",
      "updatedAt": "2022-06-12T17:57:22.174Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a628ffc882bf3a287f9c47",
      "title": "프론트 2명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a628f9c882bf3a287f9c3b",
          "62a628fdc882bf3a287f9c41",
          "62a628ffc882bf3a287f9c47",
          "62a62902c882bf3a287f9c4d",
          "62a62904c882bf3a287f9c53"
        ],
        "_id": "62a55d95c882bf3a287f9618",
        "name": "front",
        "description": "front",
        "createdAt": "2022-06-12T03:29:25.703Z",
        "updatedAt": "2022-06-12T17:57:24.735Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0c89ac882bf3a287f9024",
        "fullName": "유현gmail",
        "email": "puh0128@gmail.com",
        "createdAt": "2022-06-08T16:04:42.471Z",
        "updatedAt": "2022-06-12T18:18:44.325Z",
        "__v": 0,
        "username": "유현gmail",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655057923/user/3048881e-e044-4797-9f01-02377a186055.jpg",
        "imagePublicId": "user/3048881e-e044-4797-9f01-02377a186055"
      },
      "createdAt": "2022-06-12T17:57:19.704Z",
      "updatedAt": "2022-06-12T17:57:19.704Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a628fdc882bf3a287f9c41",
      "title": "프론트 1명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a628f9c882bf3a287f9c3b",
          "62a628fdc882bf3a287f9c41",
          "62a628ffc882bf3a287f9c47",
          "62a62902c882bf3a287f9c4d",
          "62a62904c882bf3a287f9c53"
        ],
        "_id": "62a55d95c882bf3a287f9618",
        "name": "front",
        "description": "front",
        "createdAt": "2022-06-12T03:29:25.703Z",
        "updatedAt": "2022-06-12T17:57:24.735Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0c89ac882bf3a287f9024",
        "fullName": "유현gmail",
        "email": "puh0128@gmail.com",
        "createdAt": "2022-06-08T16:04:42.471Z",
        "updatedAt": "2022-06-12T18:18:44.325Z",
        "__v": 0,
        "username": "유현gmail",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655057923/user/3048881e-e044-4797-9f01-02377a186055.jpg",
        "imagePublicId": "user/3048881e-e044-4797-9f01-02377a186055"
      },
      "createdAt": "2022-06-12T17:57:17.145Z",
      "updatedAt": "2022-06-12T17:57:17.145Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a628f9c882bf3a287f9c3b",
      "title": "프론트 0명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a628f9c882bf3a287f9c3b",
          "62a628fdc882bf3a287f9c41",
          "62a628ffc882bf3a287f9c47",
          "62a62902c882bf3a287f9c4d",
          "62a62904c882bf3a287f9c53"
        ],
        "_id": "62a55d95c882bf3a287f9618",
        "name": "front",
        "description": "front",
        "createdAt": "2022-06-12T03:29:25.703Z",
        "updatedAt": "2022-06-12T17:57:24.735Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0c89ac882bf3a287f9024",
        "fullName": "유현gmail",
        "email": "puh0128@gmail.com",
        "createdAt": "2022-06-08T16:04:42.471Z",
        "updatedAt": "2022-06-12T18:18:44.325Z",
        "__v": 0,
        "username": "유현gmail",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655057923/user/3048881e-e044-4797-9f01-02377a186055.jpg",
        "imagePublicId": "user/3048881e-e044-4797-9f01-02377a186055"
      },
      "createdAt": "2022-06-12T17:57:13.451Z",
      "updatedAt": "2022-06-12T17:57:13.451Z",
      "__v": 0
    }
  ]
  ```


</details>

## back
|채널|post id|title|
|-|-|-|
|back|62a62941c882bf3a287f9c5d|백엔드 0명타요|
|back|62a62943c882bf3a287f9c63|백엔드 1명타요|
|back|62a62946c882bf3a287f9c69|백엔드 2명타요|
|back|62a62948c882bf3a287f9c6f|백엔드 3명타요|
|back|62a6294ac882bf3a287f9c75|백엔드 4명타요|
|back|62a62988c882bf3a287f9c8a|[유현] 백엔드 5명타요|
|back|62a6a0b04b451f749ea47aee|전체검색테스트|

<details>
  <summary>Response data</summary>

  ```
  [
    {
      "likes": [],
      "comments": [],
      "_id": "62a6a0b04b451f749ea47aee",
      "title": "전체검색테스트",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-13T02:28:00.824Z",
      "updatedAt": "2022-06-13T02:28:00.824Z",
      "__v": 0
    },
    {
      "likes": [
        {
          "_id": "62a62a42c882bf3a287f9c99",
          "user": "62a0cf0bc882bf3a287f907c",
          "post": "62a62988c882bf3a287f9c8a",
          "createdAt": "2022-06-12T18:02:42.424Z",
          "updatedAt": "2022-06-12T18:02:42.424Z",
          "__v": 0
        }
      ],
      "comments": [],
      "_id": "62a62988c882bf3a287f9c8a",
      "title": "[유현] 백엔드 5명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-12T17:59:36.277Z",
      "updatedAt": "2022-06-12T18:02:42.434Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a6294ac882bf3a287f9c75",
      "title": "백엔드 4명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-12T17:58:34.598Z",
      "updatedAt": "2022-06-12T17:58:34.598Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a62948c882bf3a287f9c6f",
      "title": "백엔드 3명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-12T17:58:32.233Z",
      "updatedAt": "2022-06-12T17:58:32.233Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a62946c882bf3a287f9c69",
      "title": "백엔드 2명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-12T17:58:30.038Z",
      "updatedAt": "2022-06-12T17:58:30.038Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a62943c882bf3a287f9c63",
      "title": "백엔드 1명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-12T17:58:27.846Z",
      "updatedAt": "2022-06-12T17:58:27.846Z",
      "__v": 0
    },
    {
      "likes": [],
      "comments": [],
      "_id": "62a62941c882bf3a287f9c5d",
      "title": "백엔드 0명타요",
      "channel": {
        "authRequired": false,
        "posts": [
          "62a62941c882bf3a287f9c5d",
          "62a62943c882bf3a287f9c63",
          "62a62946c882bf3a287f9c69",
          "62a62948c882bf3a287f9c6f",
          "62a6294ac882bf3a287f9c75",
          "62a62988c882bf3a287f9c8a",
          "62a6a0b04b451f749ea47aee"
        ],
        "_id": "62a55de1c882bf3a287f961c",
        "name": "back",
        "description": "back",
        "createdAt": "2022-06-12T03:30:41.075Z",
        "updatedAt": "2022-06-13T02:28:00.835Z",
        "__v": 0
      },
      "author": {
        "role": "Regular",
        "emailVerified": false,
        "banned": false,
        "isOnline": false,
        "posts": [],
        "likes": [
          "62a62a42c882bf3a287f9c99"
        ],
        "comments": [],
        "followers": [],
        "following": [],
        "notifications": [],
        "messages": [],
        "_id": "62a0cf0bc882bf3a287f907c",
        "fullName": "유현naver",
        "email": "puh0128@naver.com",
        "createdAt": "2022-06-08T16:32:11.434Z",
        "updatedAt": "2022-06-12T18:29:22.721Z",
        "__v": 0,
        "username": "유현naver",
        "image": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058232/user/6ecb4177-78ea-4362-96a4-e95903a6e84a.png",
        "imagePublicId": "user/6ecb4177-78ea-4362-96a4-e95903a6e84a",
        "coverImage": "https://res.cloudinary.com/learnprogrammers/image/upload/v1655058503/user/99bff83a-15db-4b49-bedc-7ae907aebbbe.jpg",
        "coverImagePublicId": "user/99bff83a-15db-4b49-bedc-7ae907aebbbe"
      },
      "createdAt": "2022-06-12T17:58:25.258Z",
      "updatedAt": "2022-06-12T17:58:25.258Z",
      "__v": 0
    }
  ]
  ```
</details>

다른 채널에는 post가 없습니다.



