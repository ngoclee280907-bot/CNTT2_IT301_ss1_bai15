# Phản biện mã do AI viết: báo cáo khách hàng thân thiết

## 1. Các bộ dữ liệu thử

| Bộ | Dữ liệu (buyers, min_orders) | Kết quả đúng | Mã AI | Đúng/Sai | Hàm 1 / Hàm 2 |
|---|---|---|---|---|---|
| 1 | ["KH01","KH02","KH01"], 2 | KH01 | [] | Sai | KH01 / KH01 |
| 2 | ["KH01","kh01"," KH01 "], 2 | KH01 | [] | Sai | KH01 / KH01 |
| 3 | ["KH09","KH02","KH09","KH02","KH09","KH02"], 2 | KH02, KH09 | KH09, KH02 | Sai | Cả hai đúng |
| 4 | [], 2 | [] | [] | Đúng | [] / [] |
| 5 | ["KH01","KH02","KH03"], 3 | [] | [] | Đúng | [] / [] |
| 6 | ["KH09","kh09 ","KH02"," kh02"], 2 | KH02, KH09 | [] | Sai | Cả hai đúng |

## 2. Các lỗi tìm được
| Lỗi | Bộ dữ liệu | Dòng gây lỗi | Nguyên nhân |
|---|---|---|---|
| 1 | Bộ 1 | > min_orders | Thiếu dấu bằng |
| 2 | Bộ 2 | buyers.count(b) | Chưa chuẩn hóa mã khách |
| 3 | Bộ 3 | return result | Chưa sắp xếp kết quả |

### Chạy tay lỗi 1
KH01 xuất hiện 2 lần nhưng 2 > 2 sai nên không được thêm vào result

### Chạy tay lỗi 2
KH01, kh01 và KH01 có khoảng trắng bị coi là các mã khác nhau nên đếm sai

### Chạy tay lỗi 3
KH09 được thêm trước KH02. Do không sắp xếp nên kết quả bị sai thứ tự
## 3. Độ phức tạp thật của mã AI

- count() được gọi n lần, mỗi lần duyệt n phần tử
- Tổng số lượt kiểm tra là n^2
- in result: 0 lần với n khách khác nhau và ngưỡng từ 1 trở lên
- Thời gian: O(n^2)
- Bộ nhớ phụ: O(1) nếu không tính list kết quả
- Thời gian đo với 50.000 đơn: 63.5359 giây (Python 3.13.13, MacBook Intel)

## 4. Nhật ký giữ – sửa – loại bỏ

| Phần trong mã AI | Quyết định | Lý do |
|---|---|---|
| for b in buyers | Giữ | Dùng để duyệt danh sách |
| buyers.count(b) > min_orders | Sửa | Thiếu dấu bằng |
| b not in result và append | Giữ | Tránh trùng mã khách |
| return result | Sửa | Cần sắp xếp kết quả |
| Giải thích Big-O | Loại bỏ | Sai độ phức tạp thời gian |

## 5. Giải pháp thứ hai

Ý tưởng: Sắp xếp danh sách rồi đếm các mã giống nhau liên tiếp.

Mã giả:
- Chuẩn hóa mã khách
- Sắp xếp danh sách
- Duyệt và đếm các mã giống nhau
- Thêm mã đủ số đơn vào kết quả
- Trả về kết quả

| Tiêu chí | Mã AI đã sửa | Giải pháp thứ hai |
|---|---|---|
| Thời gian (Big-O) | O(n^2) | O(n log n) |
| Bộ nhớ phụ | O(n) | O(n) |
| Thời gian đo 50.000 đơn | 151.2862 giây | 0.0157 giây |
| Dễ đọc | Dễ hiểu | Khá dễ hiểu |
| 100 đơn / 50.000 đơn | Nhanh / Chậm | Nhanh / Nhanh |

Chọn giải pháp thứ hai cho báo cáo quý vì xử lý dữ liệu lớn nhanh hơn và không làm thay đổi danh sách ban đầu
