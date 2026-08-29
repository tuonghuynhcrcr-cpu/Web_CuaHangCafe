# The Space Coffee

Website bán cà phê online, xây dựng bằng ASP.NET Core MVC (.NET 8) và SQL Server.

## Chức năng
- Khách hàng: xem/tìm kiếm sản phẩm, giỏ hàng, đặt hàng, thanh toán
- Quản trị: quản lý sản phẩm, nhóm sản phẩm, hóa đơn, khách hàng, bài viết, tài khoản

## Công nghệ
ASP.NET Core MVC (.NET 8), C#, Entity Framework Core, SQL Server, Bootstrap 5, jQuery

## Cách chạy
1. Sửa `ConnectionStrings` trong `appsettings.json` cho khớp SQL Server của bạn
2. Chạy `dotnet ef database update` để tạo database
3. Chạy `dotnet run`

Thư viện frontend không đưa lên repo. Sau khi clone, chạy `libman restore` trong Visual Studio.

