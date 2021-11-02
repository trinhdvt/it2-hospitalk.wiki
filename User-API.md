## Lấy danh sách các User trong hệ thống

----
* ADMIN được phép lấy danh sách toàn bộ User

* MANAGER chỉ lấy được danh sách các User thuộc bệnh viện mà mình quản lý

* **URL**: `/api/user`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 65535 (số lượng record) |

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách các User được sắp xếp theo tên. Trong kết quả trả về có trường `code` thì ngầm hiểu đây là `id` của User (trên table thì chỉ cần hiện số thứ tự là được rồi). Vì kết quả trả về tương đối chi tiết nên chắc là sẽ không có API để xem chi tiết một User (lấy trực tiếp từ mảng ra để hiện luôn).
    
    * **Example**: 

   ```json5
   [
    {
        "age": 25,
        "job": "Doctor",
        "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
        "code": "8b0d1bbc-33ee-49aa-93a2-e15ee8f90bfb",
        "fullName": "Admin",
        "role": "ADMIN",
        "createdAt": "2021-10-23 20:29",
        "updatedAt": "2021-10-23 20:29",
        "hospitalName": "TEXAS SCOTTISH RITE HOSPITAL FOR CHILDREN",
        "active": true,
        "block": false
    },
    {
        "age": 43,
        "job": "Representative",
        "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
        "code": "c8cd9343-428a-494e-a4e6-7aaecb7a4f05",
        "fullName": "Ashlie White",
        "role": "USER",
        "createdAt": "2021-10-23 20:29",
        "updatedAt": "2021-10-23 20:29",
        "hospitalName": "OUR LADY OF THE ANGELS HOSPITAL",
        "active": true,
        "block": false
    },
    ...
  ]
  ```


* **Error Response:**

    * **Code:** `403 FORBIDDEN` - Không có quyền (Không phải ADMIN hoặc MANAGER)


## Lấy danh sách các User trong một bệnh viện bất kỳ
----
* ADMIN được phép lấy danh sách toàn bộ User thuộc một bệnh viện bất kỳ

* **URL**: `/api/hospital/{hospitalId}/user`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 65535 (số lượng record) |

* **Success Response:** Xem lại [ở trên](#lấy-danh-sách-các-user-trong-hệ-thống)