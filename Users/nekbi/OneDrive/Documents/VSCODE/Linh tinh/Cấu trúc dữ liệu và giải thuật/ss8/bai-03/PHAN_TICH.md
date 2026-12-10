# Phân tích và thiết kế: đặt cọc CellphoneS

## 1. Input / Output

| Chức năng | Dữ liệu nhập | Kết quả khi hợp lệ | Trường hợp sai |
|---|---|---|---|
| Xem toàn bộ | Chọn `1` ở menu phụ | Danh sách nối bằng `-> None`, tổng số khách | Menu phụ sai: `Lựa chọn không hợp lệ.` |
| Xem trang | Chọn `2`, vị trí bắt đầu | Tối đa 3 dòng `vị trí. mã`; trang cuối có thể ít hơn | Vị trí không nguyên: `Vị trí phải là số nguyên`; ngoài 1..n: `Vị trí phải từ 1 đến n` |
| Đặt cọc | Mã khách `KH` và 3 chữ số | Thêm cuối, trả/in mã và vị trí mới | Sai mã: `Mã khách phải có dạng KH và 3 chữ số`; trùng mã: `Khách <mã> đã có trong danh sách` |
| Chèn ưu tiên | Mã khách, vị trí 1..n+1 | Chèn tại vị trí đã chọn | Kiểm tra mã trước vị trí; lỗi vị trí theo giới hạn hiện tại |
| Hủy suất | Vị trí 1..n | Xóa khách tại vị trí, cập nhật head/tail | Danh sách rỗng: `Danh sách đặt cọc đang trống`; vị trí sai báo lỗi tương ứng |
| Thoát | Chọn `5` | `Đã lưu danh sách đặt cọc. Tạm biệt!` | Lựa chọn khác: `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

## 2. Luồng chương trình

Khởi tạo danh sách mẫu → lặp và in menu → đọc lựa chọn → gọi nghiệp vụ → in kết quả. Bắt `ValueError` để báo lỗi dữ liệu và quay lại menu. Chọn 5 thì kết thúc. Các hàm nghiệp vụ không đọc/ghi console.

## 3. Sơ đồ con trỏ khi chèn, hủy

`A -> B -> C`, với `head=A`, `tail=C`.

- Chèn đầu `X`: `X.next=A`, rồi `head=X`; tail không đổi. Danh sách rỗng thì `head=tail=X`.
- Chèn giữa `A | B`: tìm node trước vị trí là `A`; đặt `X.next=A.next`, rồi `A.next=X`. Tail không đổi.
- Chèn cuối: `tail.next=X`, rồi `tail=X` (tương đương đặt sau vị trí n).
- Hủy cuối: tìm node trước tail (`B`), đặt `B.next=None`, rồi `tail=B`.
- Hủy đầu: `head=head.next`; nếu thành rỗng thì đặt cả `head` và `tail` về `None`.

## 4. Số node đi qua và Big-O

| Phương thức | Node đi qua | Big-O |
|---|---:|---:|
| `get(k)` | Tối đa k+1 | O(n) |
| `insert_at(k)` | 0 nếu đầu; tối đa k node để tới vị trí | O(n) |
| `remove_at(k)` | 0 nếu đầu; tối đa k node để tới node trước | O(n) |
| `page(start)` | start−1 để tới đầu trang, tối đa 3 node để đọc | O(n) |

`count()` duyệt toàn bộ nên O(n); các thao tác nghiệp vụ cần biết vị trí cuối hoặc giới hạn cũng gọi đếm khi cần.

## 5. So với list Python

Chèn đầu danh sách liên kết đơn đổi một vài liên kết, O(1), không dời phần tử. Chèn đầu list Python cần dịch chuyển n phần tử, O(n). Đổi lại, truy cập theo chỉ số của list Python là O(1), còn danh sách liên kết phải duyệt O(n). Mỗi node liên kết cần thêm tham chiếu `next`.
