Welcome to the it2-hospitalk document!

### Server

* Địa chỉ Server: `http://illusion.codes:8080`

### Một vài lưu ý

1. Tất cả các API endpoint đều bắt đầu với `/api`. Nếu có sử dụng `proxy` trong `package.json` thì nên để giá trị là `http://illusion.codes:8080/`

2. Hầu hết các request gặp lỗi thì body trả về sẽ có dạng như này, kèm theo status code tương ứng trong http response.


    ```json5
    {
       'message': 'Invalid ...',
       'status': 'BAD_REQUEST',
       'path': '/api/...'
    }
    ```


3. Khi gửi bất kỳ request nào thì cũng nên có Header `Authorization: Bearer <jwt>` (có thể dùng `axios interceptor` hoặc tương tự)

### Một vài tài khoản để đăng nhập

  | username  | password   | role     |
  | ----------|:------     | -------- |
  | `admin1`  | `admin1`   | ADMIN    |
  | `manager1`| `manager1` | MANAGER  |
  | `user123456`   | `user123456`    | USER     |
