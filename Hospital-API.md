## Lấy danh sách các bệnh viện trong hệ thống

----
* ~~Chỉ ADMIN~~ Ai cũng được phép sử dụng chức năng này

* **URL**: `/api/hospital`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 65535 (số lượng record) |

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách các bệnh viện được sắp xếp theo ngày tạo.
    
    * **Example**: 

   ```json5
   [
    {
        "id": 1,
        "name": "TW Hue",
        "address": "Thua Thien Hue",
        "createdAt": "2021-10-31 20:20",
        "updatedAt": "2021-10-31 20:20"
    },
    {
        "id": 2,
        "name": "Cu Chi Hospital",
        "address": "Cu Chi District, Ho Chi Minh",
        "createdAt": "2021-10-31 20:20",
        "updatedAt": "2021-10-31 20:20"
    },
    ...
  ]
  ```


* **Error Response:**

    * **Code:** ~~`403 FORBIDDEN` - Không có quyền (Không phải ADMIN)~~
