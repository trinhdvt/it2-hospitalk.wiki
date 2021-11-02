## Lấy danh sách các channel trong hệ thống

----
* ADMIN được phép xem toàn bộ các channel trong hệ thống

* MANAGER chỉ được phép xem các channel mà mình đã tạo

* **URL**: `/api/channel`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 65535 (số lượng record) |

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách các channel được sắp xếp theo ngày tạo.
    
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


* **Error Response:**

    * **Code:** `403 FORBIDDEN` - Không có quyền

## Lấy danh sách các channel trong một bệnh viện

----

* Chỉ dành cho ADMIN, được phép xem các channel trong một bệnh viện

* **URL**: `/api/hospital/{hospitalId}/channel`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 65535 (số lượng record) |

* **Success Response:** Xem lại [ở trên](#lấy-danh-sách-các-channel-trong-hệ-thống)