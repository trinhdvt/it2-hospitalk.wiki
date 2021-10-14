# Auth API Document

## Table of contents

* [Đăng nhập](#đăng-nhập)
* [Tạo code đăng ký cho User](#Tạo-code-đăng-ký)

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
