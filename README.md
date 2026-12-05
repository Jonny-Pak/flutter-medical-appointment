# MedicalApp

- `medical-appointment-api/` — ASP.NET Core Web API (.NET 10), SQL Server
- `medical-appointment-app/` — Flutter

## Triển khai API lên Northflank

Trong Combined Service, chọn nhánh `main` và phương thức build Dockerfile.

| Thiết lập | Giá trị |
| --- | --- |
| Dockerfile path | `/medical-appointment-api/Dockerfile` |
| Build context | `/medical-appointment-api` |
| Networking | HTTP, cổng nội bộ `8080` |

Khai báo các biến môi trường runtime `ASPNETCORE_ENVIRONMENT=Production`,
`ConnectionStrings__DefaultConnection`, `Jwt__Key`, `Jwt__Issuer` và
`Jwt__Audience`. Dùng chuỗi kết nối SQL Server mà container có thể truy cập
và lưu chuỗi kết nối cùng khóa JWT trong Secrets của Northflank.

Seeder hiện có tạo tài khoản quản trị mẫu với mật khẩu cố định khi cơ sở
dữ liệu thiếu quản trị viên đang hoạt động. Thiết lập tài khoản quản trị
riêng và xử lý tài khoản mẫu trước khi mở cổng Public.

Sau khi deploy, gọi `GET /api/departments` trên miền HTTPS của service
để kiểm tra API và kết nối SQL Server.
