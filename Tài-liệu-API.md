Danh sách API

![image](https://user-images.githubusercontent.com/22742444/149619926-e37488ce-aa72-4ea1-b4fa-f506fa76abc9.png)

1. [/api/user - POST](#apiuser---post)
2. [/api/user/{email} - GET](#apiuseremail---get)
3. [/api/user/{email} - PUT](#apiuseremail---put)
4. [/api/login - POST](#apilogin---post)
5. [/api/logout - DELETE](#apilogout---delete)

## /api/user - POST
mô tả: cho phép đăng ký user mới

|Param|Type|Required|Sample|
|---|---|---|---|
|email|String|✔︎|anhmantk@gmail.com|
|password|String|✔︎||
|name|String|✔︎|ManNV|
|age|Integer||10|
|address|String||
|tel|String||
|gender|Integer|0 hoặc 1|

### Response 
|Exception/Success|Code|sample|
|---|---|---|
|password|200|`{"data":{"email":"mannv@gmail.com","name":"mannv","age":"51","address":"Hoai Duc - Ha Noi","tel":"0904488452","gender":"0","updated_at":"2022-01-15 12:16:17","created_at":"2022-01-15 12:16:17"}}`|
|ValidatorException|422|`{"error":true,"message":{"email":["The email has already been taken."],"name":["The name field is required."]}}`|
|Exception|500||


## /api/user/{email} - PUT
mô tả: sửa thông tin user theo email, **yêu cầu phải có token để xác thực**

|Param|Type|Required|Sample|
|---|---|---|---|
|name|String|✔︎|ManNV|
|age|Integer||10|
|address|String||
|tel|String||
|gender|Integer|0 hoặc 1|

### Response 
|Exception/Success|Code|sample|
|---|---|---|
|password|200|`{"data":{"email":"mannv@gmail.com","name":"mannv","age":"51","address":"Hoai Duc - Ha Noi","tel":"0904488452","gender":"0","updated_at":"2022-01-15 12:16:17","created_at":"2022-01-15 12:16:17"}}`|
|ValidatorException|422|`{"error":true,"message":{"email":["The email has already been taken."],"name":["The name field is required."]}}`|
|Exception|403|{"error":true,"message":"Forbidden"}|
|Exception|404|{"error":true,"message":"No query results for model [App\\Entities\\User] mannv9@gmail.com"}|
|Exception|401|{"error":true,"message":"Unauthenticated"}|
|Exception|500||

## /api/user/{email} - GET
mô tả: lấy thông tin user theo email, **yêu cầu phải có token để xác thực**

### Response 
|Exception/Success|Code|sample|
|---|---|---|
|password|200|`{"data":{"email":"mannv@gmail.com","name":"mannv","age":"51","address":"Hoai Duc - Ha Noi","tel":"0904488452","gender":"0","updated_at":"2022-01-15 12:16:17","created_at":"2022-01-15 12:16:17"}}`|
|Exception|403|{"error":true,"message":"Forbidden"}|
|Exception|404|{"error":true,"message":"No query results for model [App\\Entities\\User] mannv9@gmail.com"}|
|Exception|401|{"error":true,"message":"Unauthenticated"}|




## /api/login - POST
mô tả: đăng nhập - cấp token để xử dụng xác thực cho các API cần xác thực

|Param|Type|Required|Sample|
|---|---|---|---|
|email|String|✔︎|anhmantk@gmail.com|
|password|String|✔︎||

### Response 
|Exception/Success|Code|sample|
|---|---|---|
|password|200|`{"data":"eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwOlwvXC9sb2NhbGhvc3RcL2FwaVwvbG9naW4iLCJpYXQiOjE2NDIyNDk2MTMsImV4cCI6MTY0MjI1MzIxMywibmJmIjoxNjQyMjQ5NjEzLCJqdGkiOiJtNjRvdDZqczB2ZHVVb2t1Iiwic3ViIjoibWFubnZAZ21haWwuY29tIiwicHJ2IjoiZjkzMDdlYjVmMjljNzJhOTBkYmFhZWYwZTI2ZjAyNjJlZGU4NmY1NSJ9.7VHl9HK0VxvxT1XbNhC6cEG0tF8pWbhLBmjTkik2ddQ"}`|
|ValidatorException|422|`{"error":true,"message":{"email":["The email field is required."],"password":["The password field is required."]}}`|
|Exception|401|{"error":true,"message":"Unauthorized"}|
|Exception|500||

## /api/logout - DELETE
mô tả: đăng xuất, thực hiện huỷ token đã cấp

### Response 
|Exception/Success|Code|sample|
|---|---|---|
|password|200|`{"logout":true,"message":"logout successful"}`|
|Exception|401|{"error":true,"message":"Unauthorized"}|