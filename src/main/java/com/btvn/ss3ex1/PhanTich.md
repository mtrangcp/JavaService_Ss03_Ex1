1.     Trình bày khái niệm Web Service. Cho ví dụ thực tế:
   Web Service là một cơ chế cho phép các ứng dụng khác nhau, dù được phát triển bằng ngôn ngữ hay nền tảng nào, vẫn có 
thể "giao tiếp" và "trao đổi dữ liệu" với nhau qua mạng dùng các giao thức chuẩn. Nó đóng vai trò như một "phiên dịch viên" 
và "người quản lý cửa" tập trung. Thay vì mỗi ứng dụng tự loay hoay với dữ liệu, chúng sẽ gửi yêu cầu đến Web Service, 
và Web Service sẽ xử lý logic nghiệp vụ, truy cập dữ liệu và trả về kết quả theo một định dạng đã thống nhất.

vd:
@GetMapping("/products")
public List<Product> getAllProducts() {
Product product1 = new Product("P001", "Laptop XYZ", 1200.0);
Product product2 = new Product("P002", "Smart Phone ABC", 800.0);
Product product3 = new Product("P003", "Wireless Headphone", 150.0);
    return Arrays.asList(product1, product2, product3); 
}

2.    Hoàn thành bảng so sánh sau giữa SOAP và REST (ít nhất 4 tiêu chí):
                    SOAP                                    REST
Giao thức:          HTTP, SMTP, TCP, FTP, ...               chủ yếu HTTP, HTTPS
Định dạng           chỉ XML                                 XML, Json, Text, HTML
Trạng thái          Stateful hoặc Stateless                 Stateless
Tính dễ dàng        Phức tạp hơn, cấu hình nhiều            Đơn giản hơn, dễ triển khai
triển khai

3.  Cho đoạn dữ liệu sau đang được viết dưới dạng JSON, hãy chuyển đổi sang XML tương ứng:
{
    "sinhvien":{
        "maso": "SV001",
        "hoten": "Nguyen van A",
        "diem": [8.5,7.0, 9.0]
    }
}

==> XML
<sinhvien>
    <maso>SV001</maso>
    <hoten>Nguyen van A</hoten>
    <diem>8.5</diem>
    <diem>7.0</diem>
    <diem>9.0</diem>
</sinhvien>


4.  Nêu ưu điểm của JSON so với XML trong truyền tải dữ liệu qua Web Service (ít nhất 2 điểm).
- Dữ liệu ngắn gọn hơn, ít thẻ nên dung lượng nhỏ hơn XML.
- Xử lý nhanh hơn, parse dễ hơn trên ứng dụng web.
- Dễ đọc, dễ viết hơn.
- Tương thích tốt với JavaScript và API hiện đại.




