## Tạo form chuyển viện (Chỉ dành cho USER)

----
Trả về form chuyển viện đã tạo

* **URL**: `/api/transfer-form`

* **Method:** `POST`

* **Headers:** `Authorization: Bearer <jwt>`

* **Request Params** `Content-Type: application/x-www-form-urlencoded`

  | Name         | Type     | Description    |
  | ----------   |:------:  | ------------  |
  | `title`   | `string` |  |
  | `toHospitalId`   | `int` | Xem lại [API Lấy danh sách các bệnh viện](https://github.com/trinhdvt/it2-hospitalk/wiki/Hospital-API#l%E1%BA%A5y-danh-s%C3%A1ch-c%C3%A1c-b%E1%BB%87nh-vi%E1%BB%87n-trong-h%E1%BB%87-th%E1%BB%91ng) |
  | `patientProfile`   | `url` | Dùng [API upload file](#Upload-1-file-lên-server) để lấy url |
  | `medicalSummary`   | `url` | Dùng [API upload file](#Upload-1-file-lên-server) để lấy url |
  | `reason`   | `string` |  |
  | `doctorDiagnosis`   | `string` |  |

* **Success Response:**

    - **Code:** `200 OK`
      
      **Content:** Form vừa tạo

    * **Example:**

    ```json5
    {
    "formId": 2,
    "title": "#Don_xin_de_nghi_chuyen_vien",
    "patientProfile": "https://file.url",
    "medicalSummary": "https://file.url",
    "reason": "Lack of man power",
    "doctorDiagnosis": "COVID-19",
    "toHospital": {
        "id": 2,
        "name": "Cu Chi Hospital",
        "address": "Cu Chi District, Ho Chi Minh",
        "createdAt": "2021-10-31 13:20",
        "updatedAt": "2021-10-31 13:20"
    },
    "fromHospital": {
        "id": 12,
        "name": "DANIELS MEMORIAL HOSPITAL",
        "address": "Suite 179 577 Jacobs Underpass, East Numbers, CA 12505-7017",
        "createdAt": "2021-10-31 13:20",
        "updatedAt": "2021-10-31 13:20"
    },
    "contact": "312.515.6712",
    "accepted": false
  }
  ```

## Lấy danh sách form chuyển viện (USER và MANAGER)

----
* Nếu là USER, trả về danh sách các form đã tạo

* Nếu là MANAGER, trả về danh sách các form gửi tới bệnh viện của mình

* **URL**: `/api/transfer-form`

* **Method:** `GET`

* **Headers:** `Authorization: Bearer <jwt>`

* **Success Response:**

    - **Code:** `200 OK`
      
      **Content:** Như trên, nhưng mà là 1 list

## Phê duyệt form chuyển viện (MANAGER)

----
* MANAGER phê duyệt form chuyển viện gửi tới bệnh viện của mình

* **URL**: `/api/transfer-form/{formID}`

* **Method:** `PUT`

* **Headers:** `Authorization: Bearer <jwt>`

* **Success Response:**

    - **Code:** `204 NO_CONTENT`
      
* **Error Response:**

    - Không tồn tại form, ...


## Upload 1 file lên server

----
Trả về một đường dẫn public có thể truy cập được

* **URL**: `/api/file`

* **Method:** `POST`

* **Headers:** `Authorization: Bearer <jwt>`

* **Request Body:** `Content-Type: multipart/form-data`

  | Name     | Type       | Description  | 
  | -------- |:------:    | ------------ | 
  | `file`  | `multipart`| File cần up     | 
  
* **Success Response:**

    * **Code:** `200 OK` - Kèm theo đường dẫn public có thể truy cập được
    
    * **Example:**
  
```json5
{
	"fileUrl": "https://it2-file.s3-ap-southeast-1.amazonaws.com/1639839001339_tengyart-kSvpTrfhaiU-unsplash.jpg"
}
```
  
* **Error Response:**

    * **Code**: `403 FORBIDDEN` - Chưa đăng nhập