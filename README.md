# bai tap 2 HỆ QUẢN TRỊ CƠ SỞ DỮ LIỆU
- Họ và Tên: Trương Văn Hải
- Lớp: K59.KMT.K01
- MSSV:K235480106021
- Chủ đề: Quản lý thư viện
# Phần 1: Thiết kế và Khởi tạo Cấu trúc Dữ liệu 
# Hệ Thống Quản Lý Thư Viện (Basic Database Design)

Dự án này trình bày cấu trúc cơ sở dữ liệu cơ bản cho hệ thống quản lý thư viện, bao gồm sơ đồ quan hệ thực thể (ERD) và script khởi tạo trên SQL Server.

## 1. Sơ đồ Quan hệ Thực thể (ERD)
Hệ thống được thiết kế tối ưu với 3 bảng cốt lõi và các mối quan hệ logic:

* **[TheLoai] (Thể loại sách):** Phân loại các dòng sách khác nhau.
    * *Quan hệ:* 1 - N với bảng **Sach** (Một thể loại có nhiều đầu sách).
* **[Sach] (Thông tin sách):** Lưu trữ chi tiết về tên, giá và số lượng.
    * *Quan hệ:* 1 - N với bảng **PhieuMuon** (Một cuốn sách có thể xuất hiện trên nhiều phiếu mượn).
* **[PhieuMuon] (Thông tin mượn trả):** Quản lý các giao dịch thực tế của độc giả.

---

## 2. Các Thành Phần Chi Tiết

### Quy tắc đặt tên & Cấu trúc
* **PascalCase:** Sử dụng kiểu viết hoa chữ cái đầu (ví dụ: `TenTheLoai`, `SoLuongTon`) giúp tăng tính dễ đọc cho mã nguồn.
* **Safety Syntax:** Sử dụng cặp ngoặc `[ ]` để bọc tên bảng/trường, tránh xung đột với các từ khóa mặc định của SQL Server.

### Ràng buộc và Kiểu dữ liệu

| Thành phần | Ký hiệu | Giải thích |
| :--- | :--- | :--- |
| **Primary Key** | `PK` | Định danh duy nhất (Identity tự tăng) cho mỗi bản ghi tại `MaTheLoai`, `MaSach`, `MaPhieu`. |
| **Foreign Key** | `FK` | Tạo liên kết logic giữa các bảng (ví dụ: `MaTheLoai` trong bảng Sach nối về bảng TheLoai). |
| **Check Constraint** | `CK` | Đảm bảo tính toàn vẹn: `SoLuongTon >= 0` và `DiemTinNhiem` trong khoảng $0 \dots 10$. |
| **Data Types** | - | `NVARCHAR` (hỗ trợ Unicode tiếng Việt), `MONEY` (tài chính), `DATETIME` (thời gian), `FLOAT` (chỉ số). |

---

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ae8a0731-0e8c-4492-a6db-56ae634d60a1" />
ảnh tạo database QuanLyThuVien_K235480106021
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/591333d8-5f85-4128-b77a-820390705ef4" />
ảnh tạo 3 bảng Sach, PhieuMuon, TheLoai thành công


# Phần 2: Xây dựng Function
# SQL Server Functions: System & User-Defined (UDF)

Trong phần này, chúng ta sẽ khám phá sức mạnh của các hàm trong SQL Server để xử lý dữ liệu thông minh và đóng gói logic nghiệp vụ.

## 1. Các Hàm Hệ Thống Đặc Sắc (System Built-in Functions)
Hệ thống cung cấp sẵn các "nguyên tử" logic mạnh mẽ. Dưới đây là những hàm cực kỳ hữu ích trong quản lý dữ liệu thực tế:

* **`COALESCE(val1, val2, ...)`**: Trả về giá trị đầu tiên khác `NULL`. 
    * *Ứng dụng:* Thay thế các khoảng trống dữ liệu bằng giá trị mặc định trong báo cáo.
* **`DATEDIFF(unit, start, end)`**: Tính toán khoảng cách thời gian.
    * *Ứng dụng:* Tính ngày quá hạn trả sách, tính tuổi độc giả.
* **`FORMAT()`**: Định dạng dữ liệu theo vùng quốc gia (Culture).
    * *Ứng dụng:* Hiển thị tiền tệ VNĐ hoặc định dạng ngày tháng kiểu Việt Nam.

---

## 2. Hàm Do Người Dùng Định Nghĩa (User-Defined Functions - UDF)
Tại sao cần tự viết hàm? SQL có sẵn nhiều hàm nhưng chúng ta cần UDF để:
1. **Đóng gói nghiệp vụ:** Tính tiền phạt, xếp hạng độc giả... theo quy định riêng.
2. **Tái sử dụng:** Viết một lần, gọi ở mọi nơi (SELECT, WHERE, JOIN).
3. **Làm sạch Code:** Giúp câu lệnh SQL chính gọn gàng, dễ bảo trì.

### Phân loại các loại hàm (UDF)

| Loại Hàm | Trả về | Khi nào dùng? |
| :--- | :--- | :--- |
| **Scalar Function** | Một giá trị duy nhất | Tính toán con số, chuỗi hoặc kiểm tra điều kiện (Ví dụ: Tính tiền phạt). |
| **Inline Table-Valued** | Một bảng dữ liệu | Giống như một "View" có tham số, hiệu năng cực cao khi cần lọc dữ liệu. |
| **Multi-statement TVF** | Một bảng dữ liệu | Dùng khi logic phức tạp, cần vòng lặp, `IF-ELSE` hoặc bảng tạm. |

---
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6cfa3009-5046-45d3-a6e9-b12108d5a1c8" />
ảnh chèn thêm thông tin
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ca6f6d1f-7166-4b61-9a74-b4d9cf1c5f9f" />
ảnh Scalar Function: Tính tiền phạt quá hạn
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9f8ca95b-fd2e-41fc-bee3-bff115e1e12a" />
ảnh Inline Table-Valued Function: Tìm sách theo khoảng giá
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/44e7354d-f11e-46c2-91f7-460acdfd121d" />
ảnh Multi-statement Table-Valued Function: Thống kê tình trạng sách


# Phần 3: Xây dựng Store Procedure 
# SQL Server Stored Procedures (SP)

Stored Procedure là một tập hợp các câu lệnh T-SQL được lưu trữ trong Database. Khác với Function, SP có khả năng thực hiện các thao tác thay đổi dữ liệu (CUD) và xử lý các kịch bản nghiệp vụ phức tạp.

## 1. Tìm hiểu về System Stored Procedures
SQL Server cung cấp sẵn các SP hệ thống (thường bắt đầu bằng `sp_`) để quản lý đối tượng:

* **`sp_help '[TenDoiTuong]'`**: Xem nhanh cấu trúc, kiểu dữ liệu và ràng buộc của bảng.
* **`sp_helptext '[TenHam_SP]'`**: Hiển thị mã nguồn của hàm hoặc SP đã viết (Cực kỳ hữu ích khi cần bảo trì).
* **`sp_rename`**: Đổi tên các đối tượng mà không cần xóa đi tạo lại.

---

## 2. Thực hành viết User-Defined Stored Procedures

Trong dự án này, các SP được xây dựng để giải quyết 3 bài toán điển hình:

### A. Kiểm tra điều kiện logic trước khi INSERT
Đảm bảo tính toàn vẹn dữ liệu từ tầng Database (Ví dụ: Giá sách không được $\leq 0$).

### B. Sử dụng tham số OUTPUT
Lấy giá trị trả về (như tổng số lượng, mã định danh vừa tạo) để sử dụng cho các bước xử lý tiếp theo trong ứng dụng.

### C. Trả về tập kết quả (Result Set) phức tạp
Thực hiện các phép JOIN nhiều bảng và tích hợp thêm các hàm (UDF) đã viết để tạo ra một báo cáo chi tiết chỉ với một dòng lệnh gọi.

---

## 3. So sánh Stored Procedure vs. Function

| Đặc điểm | Stored Procedure | Function |
| :--- | :--- | :--- |
| **Giá trị trả về** | Không bắt buộc (hoặc dùng `OUTPUT`) | Bắt buộc phải trả về giá trị/bảng. |
| **Thay đổi dữ liệu** | Cho phép `INSERT`, `UPDATE`, `DELETE`. | Chỉ cho phép `SELECT` (Read-only). |
| **Cách sử dụng** | Gọi bằng lệnh `EXEC`. | Dùng trực tiếp trong `SELECT`, `WHERE`. |
| **Tính ứng dụng** | Dùng để thực thi các tác vụ nghiệp vụ. | Dùng để tính toán hoặc lọc dữ liệu. |

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/72cfbf40-8f14-4b10-badf-c5d6483755e4" />
ảnh SP thực hiện INSERT có kiểm tra điều kiện logic
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/f6f82a49-8cd5-4d77-92cf-dd25849d73eb" />
ảnh SP sử dụng tham số OUTPUT
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ce45b7b7-6bb0-4657-ad80-4721f75fbac6" />
ảnh SP trả về tập kết quả (Result set) từ việc Join nhiều bảng

# Phần 4: Trigger và Xử lý logic nghiệp vụ
# SQL Server Triggers: Tự động hóa và Rủi ro hệ thống

Trigger là một dạng Stored Procedure đặc biệt, tự động thực thi khi có một sự kiện (INSERT, UPDATE, DELETE) xảy ra trên bảng.

## 1. Trigger tự động cập nhật dữ liệu thực tế
Trong quản lý thư viện, việc đảm bảo tính nhất quán giữa "Phiếu mượn" và "Số lượng kho" là cực kỳ quan trọng. 

* **Mục tiêu:** Khi thêm 1 dòng vào `PhieuMuon`, số lượng tại bảng `Sach` phải tự động giảm đi 1.
* **Loại:** `AFTER INSERT`.
* **Cơ chế:** Sử dụng bảng tạm `inserted` (chứa dữ liệu vừa được thêm vào) để xác định cuốn sách nào cần cập nhật.

---

## 2. Thử nghiệm Trigger vòng lặp (Recursive Trigger)
Đây là bài học quan trọng về thiết kế hệ thống để tránh lỗi **Infinite Loop**.

### Kịch bản "Đá bóng qua lại":
1. **Trigger A:** Khi `Sach` cập nhật -> Tự động cập nhật `GhiChu` bên `PhieuMuon`.
2. **Trigger B:** Khi `PhieuMuon` cập nhật `GhiChu` -> Quay lại cập nhật `SoLuongTon` bên `Sach`.

### Kết quả:
Hệ thống sẽ báo lỗi:
> *Maximum stored procedure, function, trigger, or view nesting level exceeded (limit 32).*

### Bài học rút ra:
* **Tính nguy hiểm:** Trigger chạy ngầm (Background), dễ gây treo Server hoặc cạn kiệt tài nguyên.
* **Giới hạn hệ thống:** SQL Server chỉ cho phép gọi chồng chéo (Nesting) tối đa **32 cấp** để bảo vệ tài nguyên.
* **Lời khuyên:** Hạn chế lạm dụng Trigger cho các logic nghiệp vụ phức tạp. Hãy ưu tiên dùng **Stored Procedure** để dễ kiểm soát và Debug.

---
## Tổng kết Dự án
Dự án đã đi qua 4 giai đoạn quan trọng:
1. **Thiết kế Database & ERD**: Xây dựng cấu trúc chuẩn.
2. **UDF (Functions)**: Tối ưu hóa việc tính toán.
3. **Stored Procedures**: Đóng gói logic nghiệp vụ.
4. **Triggers**: Tự động hóa và quản trị rủi ro.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/9ed4a9c7-abb7-491f-b5dc-7ff5229df754" />
ảnh Trigger tự động cập nhật dữ liệu thực tế
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a67cf774-cef3-46eb-81ce-4e0dc92fd4f8" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/91d0eed7-6f80-489f-aa25-2d448459a174" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fc02c50a-4f9d-41ac-a42d-65e974577e27" />
ảnh Thử nghiệm Trigger vòng lặp

# Phần 5: Cursor và Duyệt dữ liệu
# SQL Server Cursor vs. Set-based Processing

Trong quản trị cơ sở dữ liệu, việc lựa chọn phương pháp duyệt dữ liệu ảnh hưởng trực tiếp đến hiệu năng hệ thống. Phần này so sánh giữa **Cursor** (vòng lặp) và **Set-based** (xử lý tập hợp).

## 1. Cursor: Xử lý từng dòng (Row-by-row)
Cursor cho phép chúng ta duyệt qua từng bản ghi trong một tập kết quả và thực hiện các thao tác logic phức tạp trên từng bản ghi đó.
* **Cơ chế:** Khai báo -> Mở -> Duyệt (Fetch) -> Vòng lặp (While) -> Đóng & Giải phóng.
* **Ưu điểm:** Dễ hiểu với những người có nền tảng lập trình (C++, Java, Python) vì nó giống như vòng lặp `for` hoặc `while`.

## 2. Set-based: Xử lý tập hợp (SQL Thuần)
Đây là cách tiếp cận "đặc sản" của SQL. Thay vì đi từng dòng, chúng ta ra lệnh cho SQL Server xử lý toàn bộ bảng dữ liệu cùng một lúc.
* **Ưu điểm:** Tốc độ cực nhanh, tối ưu hóa tài nguyên hệ thống.
* **So sánh:** Cursor giống như đi giao từng tờ báo cho từng nhà, còn Set-based giống như phát thanh qua loa phường để tất cả cùng nghe một lúc.

## 3. Khi nào "bắt buộc" dùng Cursor?
Dù Set-based rất mạnh, nhưng Cursor vẫn có chỗ đứng khi gặp bài toán: **Dữ liệu dòng sau phụ thuộc vào kết quả tính toán của dòng trước.**

* **Ví dụ tiêu biểu:** Bài toán tất toán công nợ theo phương pháp **FIFO (First In, First Out)**. 
    * Bạn cần trừ dần số dư (Balance) qua từng hóa đơn nợ. 
    * SQL thuần rất khó để "mang" số dư còn lại từ dòng này sang dòng khác một cách linh hoạt. Cursor xử lý việc này cực kỳ đơn giản thông qua các biến trung gian.

---

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/255525fc-90b2-4ebc-a912-d112dd214fd5" />
ảnh Sử dụng CURSOR để xử lý dữ liệu
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/61458d54-475d-4fa6-b419-4bfad2e4e627" />
ảnh Giải quyết không dùng CURSOR


3. Bài toán chỉ CURSOR mới giải quyết được (hoặc SQL thuần cực khó)

Theo logic của mình, Cursor sẽ trở nên "bất khả thay thế" hoặc vượt trội khi gặp bài toán: Dữ liệu dòng sau phụ thuộc vào kết quả tính toán của dòng trước.

Ví dụ: Bài toán "Tất toán công nợ theo phương pháp FIFO (Nhập trước xuất trước)"Giả sử một độc giả nợ nhiều khoản tiền phạt khác nhau qua nhiều năm. Hôm nay họ đến trả 500.000đ.

- Dòng 1: Nợ 200.000đ ---> Lấy 500k trả, còn dư 300k.
- Dòng 2: Nợ 400.000đ ---> Lấy 300k dư trả, còn nợ lại 100k.
- Dòng 3: Dừng lại vì đã hết tiền trả.

Tại sao SQL thuần khó giải quyết?

Lệnh SELECT hay UPDATE thông thường thực hiện trên toàn bộ tập dữ liệu cùng lúc. Nó không có khái niệm "số dư còn lại sau khi trả dòng trước" để mang sang dòng sau một cách linh hoạt. Trong khi đó, Cursor cho phép bạn dùng một biến Variable để lưu trữ số dư và cập nhật nó liên tục sau mỗi bước duyệt dòng.
