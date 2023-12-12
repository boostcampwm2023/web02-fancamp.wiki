




## MongoDB

```tsx
// MySQL
let startQueryTime = new Date();

let result = await this.chatService.getPreviousChats(
  campName,
  request.cookies['publicId'],
  cursor,
);
let endQueryTime = new Date();
let executionTime = endQueryTime.getTime() - startQueryTime.getTime();

console.log(`MySQL Query execution time: ${executionTime} milliseconds`);

// MongoDB 
startQueryTime = new Date();

await this.chatService.getPreviousChats2(
  campName,
  request.cookies['publicId'],
  cursor,
);
endQueryTime = new Date();
executionTime = endQueryTime.getTime() - startQueryTime.getTime();

console.log(`MongoDB Query execution time: ${executionTime} milliseconds`);
```

이런식으로 아예 모든 로직 자체의 성능을 비교해보고자 했다

`getPreviousChats`, `getPreviousChats2` 는 쿼리만 다르고 나머지 로직은 같은 서비스 함수이다.

데이터는 100000개 100K 십만개

```tsx
MySQL Query execution time: 91 milliseconds
MongoDB Query execution time: 177 milliseconds
```

MySQL가 더 빠른데….?

---

## MongoDB 성능 늘리기 - 인덱스 추가

```tsx
from pymongo import MongoClient

def create_indexes():
    # MongoDB 연결 설정
    client = MongoClient('mongodb://localhost:27017/')
    db = client['test']
    collection = db['chatmongodbs']

    # userId !== masterId 인 경우
    collection.create_index([("senderId", 1), ("masterId", 1), ("createdAt", -1)])

    # userId === masterId 인 경우
    collection.create_index([("masterId", 1), ("createdAt", -1)])

    # 연결 닫기
    client.close()

if __name__ == "__main__":
    create_indexes()
```

저희 조회 쿼리가 사용하는 조건들에 대한 index를 추가했습니다

`senderId`, `masterId`로 찾고 `createdAt`로 정렬된 인덱스

`masterId`로 찾고 `createdAt`로 정렬된 인덱스

### 결과

```tsx
MySQL Query execution time: 59 milliseconds
MongoDB Query execution time: 72 milliseconds
```

더 빨라지긴 했는데, MySQL보다 평군적으로 더 오래 걸린다.

---

`100만개`의 data를 넣어보자

```tsx
MySQL Query execution time: 619 milliseconds
MongoDB Query execution time: 550 milliseconds
MySQL Query execution time: 405 milliseconds
MongoDB Query execution time: 394 milliseconds
MySQL Query execution time: 349 milliseconds
MongoDB Query execution time: 401 milliseconds
```

여러번 요청하면 요청마다 다른데, 대부분 비슷하다.

알고있는 바로는 MongoDB가 MySQL에 비해 빠르다고 들었는데….

---

### 페이지네이션

페이지네이션을 20개씩만 가져와서 성능 차이가 없나?

→ 1000개씩 불러와보자

```tsx
MySQL Query execution time: 699 milliseconds
MongoDB Query execution time: 586 milliseconds
MySQL Query execution time: 621 milliseconds
MongoDB Query execution time: 538 milliseconds
MySQL Query execution time: 737 milliseconds
MongoDB Query execution time: 574 milliseconds
MySQL Query execution time: 798 milliseconds
MongoDB Query execution time: 568 milliseconds
```

이 경우에는 MongoDB가 평균적으로 빨랐다

→ 10,000개씩 가져와보자!

```tsx
MySQL Query execution time: 1267 milliseconds
MongoDB Query execution time: 797 milliseconds
MySQL Query execution time: 1009 milliseconds
MongoDB Query execution time: 621 milliseconds
MySQL Query execution time: 908 milliseconds
MongoDB Query execution time: 555 milliseconds
MySQL Query execution time: 961 milliseconds
MongoDB Query execution time: 594 milliseconds
```

훨씬 빨라졌다…!

그런데 지금 코드를 보니 join을 안하고 찾아와서 더 오래걸린 것 같다 → 쿼리수정

```tsx
MySQL Query execution time: 688 milliseconds
MongoDB Query execution time: 641 milliseconds
MySQL Query execution time: 688 milliseconds
MongoDB Query execution time: 575 milliseconds
MySQL Query execution time: 660 milliseconds
MongoDB Query execution time: 576 milliseconds
MySQL Query execution time: 681 milliseconds
MongoDB Query execution time: 616 milliseconds
MySQL Query execution time: 644 milliseconds
MongoDB Query execution time: 606 milliseconds
```

이러면 MySQL 쿼리가 MongoDB와 비슷하지만 더 오래걸리긴 한다.

그런데 페이지네이션을 우리는 항상 20개를 할거기 때문에 이건 의미가 없다…

---

## MySQL에서 Join을 한것과, Join을 하지 않고 20개 페이지를 map으로 돌아.

```tsx
// 기존 chat 돌면서 Sender를 찾아서 프로필이랑 chatName 가져왔다....
const chatsWithSender = await Promise.all(
  chats.map(async (chat) => {
    return this.getChatWithSender(chat);
  }),
);
```

```tsx
// join으로 수정
const queryBuilder = this.chatRepository
    .createQueryBuilder('chat')
    .innerJoin(User, 'user', 'chat.senderId = user.id')
    .orderBy('chat.createdAt', 'DESC')
    .where('chat.createdAt < :cursor', { cursor })
    .take(20); // 최대 20개의 결과만 가져오도록 제한
```

```tsx
MySQL Query execution time: 349 milliseconds <- 기존 map으로 20개 가져오기
MySQL Query execution time: 513 milliseconds <- join으로 바꾸고 20개 기준
```

채팅 100만개, 유저 10000개 기준 join을 안하는게 더 싸다…! 20개라서…?

하지만 join을 하면 20개나 1000개 페이지네이션의 차이는 적다.

```tsx
MySQL Query execution time: 513 milliseconds <- join으로 바꾸고 20개 기준
MySQL Query execution time: 644 milliseconds <- join 10000개 기준
```

### `채팅 100만개, 유저 10000개 기준` map과 join의 결과

|  | 20개씩 | 10,000개씩 |
| --- | --- | --- |
| map으로 유저 찾기 | 349 milliseconds | 1009 milliseconds |
| join으로 유저 찾기 | 513 milliseconds | 644 milliseconds |

→ join의 초기 cost가 비싸지만, 더 많은 처리는 훨씬 더 빠르다.

→ 따로 가져오는 방법은 처리하는 양과 거의 비례하게 늘어나버린다.

→ 유저가 채팅에 비해 현저이 적어보이지만, 유저가 많아질수록 join의 비용은 높아질거라 결과에는 변함이 없을 듯

---

## 유저 정보 수정 시

지금은 MongoDB에 

```tsx
{
  "_id": {
    "$oid": "656f250c75dd1505015c7147"
  },
  "createdAt": {
    "$date": "2023-12-05T13:26:36.748Z"
  },
  "stringContent": "버전키랑 updateAt지우고 테스트2",
  "picContent": "",
  "masterId": 1,
  "senderId": 3,
  "senderChatName": "허지원",
  "senderPublicId": "camper1",
  "senderProfileImage": ""
}
```

이런식으로 저장하고 있는데, 이렇게 하면, 나중에 송신자가 chatName을 바꾸거나, ProfileImage를 바꾸면 채팅 DB를 다 뒤져서 바궈줘야 한다…

---

# 입력 비교하기

```tsx
group("chat", function () {
  http.post(
    `${baseUrl}/chats`,
    JSON.stringify({
      stringContent: `${Math.random().toString(36).substring(2, 12)}`,
      picContent: "",
      senderId: 3,
      masterId: 1,
    }),
    {
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(),
      cookies: {
        publicId: "camper1",
        isMaster: false,
      },
    }
  );
});
```

## MySQL
<img width="1024" alt="%E1%84~1" src="https://github.com/boostcampwm2023/web02-fancamp/assets/101859033/a67b76b5-0784-4344-8947-0cc2a5fc31f4">


`http_req_duration..............: avg=123.4ms`

## MongoDB
<img width="999" alt="%E1%84~2" src="https://github.com/boostcampwm2023/web02-fancamp/assets/101859033/d1e1034e-890d-4ae6-b9ee-ece7bbe6aad4">


`http_req_duration..............: avg=162.18ms`

심지어 입력도 더 느렸다.

---

# 결론

저희 서비스는 사용자가 chatName이나 ProfileImage를 바꿔야하는데, 이런식으로 NoSQL로 따로 저장하게 되면 모든 채팅을 뒤져서 해당하는 걸 다 바꿔줘야한다

→ 그럴바엔 그냥 **MySQL**을 사용하자.

페이지네이션 → 항상 20개씩 가져오니까 **join의 초기 비용이 아깝다**. for문으로 돌자!



































































































































































































