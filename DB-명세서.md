# DB 명세서

## 사용할 DB
Redis

## DB instance 내 Database 수
3개

### 0번 DB (roomInfo) - 방에 대한 정보를 관리
```typescript
key: roomId // STRING
value: // HASH
  {
    code // STRING
    title // STRING
    createdAt // DATETIME
  }
// 예시
key: 10
value:
  {
    code: 1AB2,
    title: 푸파고와 함께 채팅할 사람
    createdAt: YYYY-MM-DD HH-MM-SS
  }
```

``` 1번 DB (roomSockets) - 방마다 들어가있는 소켓을 관리
key: roomId // STRING
value: // HASH
  {
    socketId // STRING
  }
socketId의 value:
{nickname, language} // STRING(JSON)
// 예시
key: 10
value:
  {
    msadfkjsf-sdfjkjwe: {nickname: "pupago", language: "korean"}
    ...
  }
```