## Lấy danh sách các Room chat có mình tham gia

----
* Chỉ MANAGER và USER dùng chức năng Chat

* **URL**: `/api/room`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách các chat room (sắp xếp theo `updatedAt`)
    
    * **Example**: 

   ```json5
   [
    [
    {
        "id": 4,
        "title": "#Iowa people",
        "createdAt": "2021-10-26 21:40",
        "updatedAt": "2021-10-07 19:44"
    },
    {
        "id": 5,
        "title": "#North Carolina geese",
        "createdAt": "2021-10-26 21:40",
        "updatedAt": "2021-10-07 19:46"
    },
    ...
  ]
  ```

## Lấy danh sách tin nhắn trong room

----

* **URL**: `/api/room/{roomID}/message`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách các tin nhắn (sắp xếp theo `createdAt`)
    
    * **Example**: 

   ```json5
   [
    {
        "messageId": 20,
        "sender": {
            "age": 20,
            "job": "Doctor",
            "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
            "code": "5add3f84-276c-11ec-83e9-e474989f54c5",
            "fullName": "Manager",
            "role": "MANAGER",
            "createdAt": "2021-10-23 20:29",
            "updatedAt": "2021-10-23 20:29",
            "hospitalName": "Cu Chi Hospital",
            "active": true,
            "block": false
        },
        "channelId": 15,
        "body": "Possimus debitis vel saepe deleniti nobis reprehenderit aut temporibus aliquam quia quae pariatur maxime sequi commodi accusamus numquam.",
        "createdAt": "2021-10-07 20:05"
    },
    {
        "messageId": 24,
        "sender": {
            "age": 20,
            "job": "Doctor",
            "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
            "code": "5add3f84-276c-11ec-83e9-e474989f54c5",
            "fullName": "Manager",
            "role": "MANAGER",
            "createdAt": "2021-10-23 20:29",
            "updatedAt": "2021-10-23 20:29",
            "hospitalName": "Cu Chi Hospital",
            "active": true,
            "block": false
        },
        "channelId": 15,
        "body": "Are you ok ?",
        "createdAt": "2021-10-07 20:05"
    },
  ...
  ]
  ```

## Gửi tin nhắn

----

* **URL**: `/api/room/{roomID}/message`

* **Method:** `POST`

* **Header**: `Authorization: Bearer <jwt>`

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Tin nhắn vừa tạo
    
    * **Example**: 

   ```json5
   {
	"messageId": 26,
	"sender": {
		"age": 20,
		"job": "Doctor",
		"avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
		"code": "5add3f84-276c-11ec-83e9-e474989f54c5",
		"fullName": "Manager",
		"role": "MANAGER",
		"createdAt": "2021-10-23 20:29",
		"updatedAt": "2021-10-23 20:29",
		"hospitalName": "Cu Chi Hospital",
		"active": true,
		"block": false
	},
	"channelId": 15,
	"body": "Are you ok ?",
	"createdAt": "2021-12-17 22:17"
  }
  ```

## Lắng nghe tin nhắn qua socket

* Code tham khảo: 
```javascript
<script type="text/javascript">

    let ws = null;
    let messageSubscription = null;

    function connect() {

        const socket = new SockJS("/socket-server");
        ws = Stomp.over(socket);
        
        // kết nối tới Socket
        ws.connect({}, function (frame) {
            console.log(frame);
        }, function (error) {
            console.log(error);
        });
    }

    function subscribe_room() {
        if (ws != null) {
            var roomID = 15;

            // lắng nghe tại roomID mỗi khi có tin nhắn mới
            messageSubscription = ws.subscribe(`/topic/message/${roomID}`, function (message) {
                console.log(JSON.parse(message.body)); -> xem lại kết quả phản hồi mẫu của API gửi tin nhắn
            });
        }
    }


    function disconnect() {
        if (ws != null) {
            ws.disconnect();
        }

    }
</script>

```

* [File đầy đủ](https://github.com/trinhdvt/it2-hospitalk/blob/master/src/main/resources/static/index.html#L19-L59)