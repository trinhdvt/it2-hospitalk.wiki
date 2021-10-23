## Đăng nhập

----
Trả về token hợp lệ

* **URL**: `/api/auth/login`

* **Method:** `POST`

* **Request Params** `Content-Type: application/x-www-form-urlencoded`

  | Name         | Type     | Constraint    |
  | ----------   |:------:  | ------------  |
  | `username`   | `string` | 6 -> 32 ký tự |
  | `password`   | `string` | 6 -> 32 ký tự |

* **Success Response:**

    - **Code:** `200 OK`
      
      **Content:** `token` chứa các thông tin cơ bản của người dùng

    * **Example:**

    ```json5
    {
       'token': 'eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbjEiLCJyb2xlIjoiQURNSU4iLCJmdWxsX25hbWUiOiJBZG1pbiIsImFkZHJlc3MiOiJEYSBOYW5nIiwiYXZhdGFyX3VybCI6bnVsbCwicGhvbmUiOiIxMjM0NTY3ODkiLCJqb2IiOiJEb2N0b3IiLCJleHAiOjE2MzQyMDE0MzksImlhdCI6MTYzNDE5NTQzOSwiYWdlIjoyNSwianRpIjoiOGIwZDFiYmMtMzNlZS00OWFhLTkzYTItZTE1ZWU4ZjkwYmZiIn0.9DboUL6VWwbg5-XQkOArcKOhlFcJb7NxKngNAJnVWC4',
    }
  ```

* **Error Response:**

    * **Code:** `400 BAD REQUEST` - Request không hợp lệ (sai tham số, không đúng định dạng ...)
    
    * **Code:** `401 UNAUTHORIZED` - Sai username hoặc password

    * **Code:** `423 LOCKED` - Tài khoản bị khoá

## Tạo code đăng ký

----
Admin hoặc manager tạo code để cho user đăng ký. 

- Nếu người tạo là ADMIN thì code được tạo có role là MANAGER

- Nếu người tạo là MANAGER thì code được tạo có role là USER

* **URL**: `/api/auth/code`

* **Method:** `POST`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** `Content-Type: application/x-www-form-urlencoded`

  | Name          | Type     | Constraint      |
  | ----------    |:------:  | ------------    |
  | `name`        | `string` | Ít hơn 45 ký tự |
  | `location`    | `string` | Ít hơn 255 ký tự |
  | `department`  | `string` | Ít hơn 45 ký tự |
  | `position`    | `string` | Optional |
  | `hospitalId`  | `string` | Optional |
  | `channelId`   | `string` | Optional |

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Thông tin của code vừa được tạo
    
    * **Example**: 

    ```json5
    {
    "name": "DVT",
    "location": "Da Nang",
    "department": "Hoc sinh sinh vien",
    "position": null,
    "hospitalId": 0,
    "channelId": 0,
    "code": "2677a58d-e01b-4862-86b0-129ecd784b9e"
    }
  ```

* **Error Response:**
    
    * **Code:** `400 BAD REQUEST` - Request không hợp lệ (sai tham số, không đúng định dạng ...)

    * **Code:** `403 FORBIDDEN` - Không có quyền (Không phải ADMIN hoặc MANAGER)

## Lấy danh sách các code đã tạo (nhưng chưa đăng ký)

----
Admin hoặc manager có thể xem danh sách các code đã tạo nhưng chưa được đăng ký

* **URL**: `/api/auth/code`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type     | Default              |
  | ----------    |:------:  | ------------         |
  | `page`        | `string` | 0 (page index)       |
  | `size`        | `string` | 10 (số lượng record) |

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách bao gồm thông tin về các mã code đã tạo, được sắp xếp giảm dần theo ngày tạo. Trong số thông tin trả về, chỉ cần hiển thị các trường `code`, `fullName`, `role`, `createdAt`
    
    * **Example**: 

   ```json5
   [
    {
        "age": 0,
        "code": "152e3d61-ddc9-4e16-849e-09c45af82d54",
        "fullName": "DVT",
        "role": "ADMIN",
        "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
        "createdAt": "2021-10-23 21:49",
        "updatedAt": "2021-10-23 20:29",
        "active": false,
        "block": false
    },
    {
        "age": 0,
        "code": "847085a0-f1ac-4c1b-9ad3-5885678f0aef",
        "fullName": "TAK",
        "role": "MANAGER",
        "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
        "createdAt": "2021-10-23 20:29",
        "updatedAt": "2021-10-23 20:29",
        "active": false,
        "block": false
    }, ...
  ]
  ```


* **Error Response:**

    * **Code:** `403 FORBIDDEN` - Không có quyền (Không phải ADMIN hoặc MANAGER)

## Xác thực code

----
Kiểm tra xem thử mã code có hợp lệ hay không (tồn tại và chưa được đăng ký)

* **URL**: `/api/auth/code/{code}`

* **Method:** `GET`


* **Success Response:**

    * **Code:** `204 NO_CONTENT`
      
      **Content:** Mã code hợp lệ
    
* **Error Response:**
    
    * **Code:** `404 NOT_FOUND` - Mã code đã được sử dụng hoặc không tồn tại

## Đăng ký

----
Đăng ký tài khoản và trả về token hợp lệ

* **URL**: `/api/auth/signup`

* **Method:** `POST`

* **Request Params** `Content-Type: application/x-www-form-urlencoded`

  | Name         | Type     | Constraint    |
  | ----------   |:------:  | ------------  |
  | `username`   | `string` | 6 -> 32 ký tự |
  | `password`   | `string` | 6 -> 32 ký tự |
  | `code`       | `string` | không được rỗng |

* **Success Response:**

    - **Code:** `200 OK`
      
      **Content:** `token` chứa các thông tin cơ bản của người dùng

    * **Example:**

    ```json5
    {
       'token': 'eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJhZG1pbjEiLCJyb2xlIjoiQURNSU4iLCJmdWxsX25hbWUiOiJBZG1pbiIsImFkZHJlc3MiOiJEYSBOYW5nIiwiYXZhdGFyX3VybCI6bnVsbCwicGhvbmUiOiIxMjM0NTY3ODkiLCJqb2IiOiJEb2N0b3IiLCJleHAiOjE2MzQyMDE0MzksImlhdCI6MTYzNDE5NTQzOSwiYWdlIjoyNSwianRpIjoiOGIwZDFiYmMtMzNlZS00OWFhLTkzYTItZTE1ZWU4ZjkwYmZiIn0.9DboUL6VWwbg5-XQkOArcKOhlFcJb7NxKngNAJnVWC4',
    }
  ```

* **Error Response:**

    * **Code:** `400 BAD REQUEST` - Request không hợp lệ (sai tham số, không đúng định dạng ...)
    
    * **Code:** `404 NOT_FOUND` - Mã code để đăng ký không hợp lệ

    * **Code:** `409 CONFLICT` - Username đã tồn tại