## Lấy danh sách các Help message trong hệ thống

----
* **Chỉ ADMIN** được phép lấy danh sách các Help message trong hệ thống

* **MANAGER** được phép xem các help message mà mình đã tạo

* **URL**: `/api/help`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 10 (số lượng record) |

* **Success Response:**

    * **Code:** `200 OK`
      
      **Content:** Danh sách các Help message được sắp xếp theo ngày tạo. Vì kết quả trả về tương đối chi tiết nên chắc là sẽ không có API để xem chi tiết một Help message (lấy trực tiếp từ mảng ra để hiện luôn).
    
    * **Example**: 

   ```json5
   [
    {
        "id": 9,
        "creator": {
            "age": 28,
            "job": "Coordinator",
            "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
            "code": "c7b75afa-4d2f-4d50-9d06-44894cfccaef",
            "fullName": "Mrs. Kyla Kuphal",
            "role": "USER",
            "createdAt": "2021-10-23 20:29",
            "updatedAt": "2021-10-23 20:29",
            "hospitalName": "BON SECOURS MARY IMMACULATE HOSPITAL",
            "active": true,
            "block": false
        },
        "title": "7seqi4rsiv",
        "body": "Iure assumenda doloribus reprehenderit veniam consequatur amet molestias. Velit libero eveniet earum eos quia rem dolor. Earum rerum voluptas. Deleniti nostrum repellat dicta non est voluptas dolorum.",
        "expectQuantity": 29,
        "currentQuantity": 2,
        "createdAt": "2021-10-26 21:35",
        "closedAt": null
    },
    {
        "id": 7,
        "creator": {
            "age": 44,
            "job": "Developer",
            "avatarUrl": "https://it2-hospitalk.s3.ap-southeast-1.amazonaws.com/avatar2.png",
            "code": "9c233cee-cca5-454c-8bd9-5daddce38105",
            "fullName": "Santos Bednar",
            "role": "USER",
            "createdAt": "2021-10-23 20:29",
            "updatedAt": "2021-10-23 20:29",
            "hospitalName": "NATIVIDAD MEDICAL CENTER",
            "active": true,
            "block": false
        },
        "title": "16mrf6t2q8of",
        "body": "Dolor id voluptates sit ut dolorem. Deleniti nihil dolor cupiditate similique consequuntur incidunt. Incidunt non nulla. Quia voluptatem enim quae velit.",
        "expectQuantity": 27,
        "currentQuantity": 6,
        "createdAt": "2021-10-26 21:35",
        "closedAt": "2021-10-26 21:35"
    }
  ],
  ...
  ```


* **Error Response:**

    * **Code:** `403 FORBIDDEN` - Không có quyền (Không phải ADMIN hoặc MANAGER)


## Lấy danh sách các Help message trong một bệnh viện

----
* **Chỉ ADMIN** được phép lấy danh sách các help message thuộc bệnh viện bất kì

* **URL**: `/api/hospital/{hospitalId}/help`

* **Method:** `GET`

* **Header**: `Authorization: Bearer <jwt>`

* **Request Params** 

  | Name          | Type  | Default              |
  | ----------    |:-----:| ------------         |
  | `page`        | `int` | 0 (page index)       |
  | `size`        | `int` | 10 (số lượng record) |

* **Success Response:** Xem lại [ở trên](#lấy-danh-sách-các-help-message-trong-hệ-thống)