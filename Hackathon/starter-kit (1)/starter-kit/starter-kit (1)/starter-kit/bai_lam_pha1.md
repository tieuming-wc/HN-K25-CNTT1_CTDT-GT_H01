# BÀI LÀM PHA 1 – HACKATHON 01

- **Mã đề:** 08
- **Họ tên:** Nguyễn Duy Minh
- **Lớp:** Công nghệ thông tin 1
- **Link repository:**
- **Hệ điều hành (Windows/macOS):** Window
- **Phiên bản Python (gõ `python --version`):** python 3.14.5

## 4.1. Phân tích độ phức tạp

| Hàm          | Độ phức tạp thời gian (xấu nhất) | Lý do (một câu)                                                                                        |
| ------------ | -------------------------------- | ------------------------------------------------------------------------------------------------------ |
| tim_don_giat | O(n)                             | Vòng lặp for chạy tối đa n lần để tìm mã đơn giặt trong danh sách.                                     |
| loc_trung    | O(n^2)                           | Vòng lặp for chạy n lần, bên trong dùng not in ket_qua kiểm tra tuần tự tối đa n phần tử.              |
| goi_het      | O(n^2)                           | Vòng lặp while chạy n lần, mỗi lần gọi pop(0) làm dịch chuyển các phần tử còn lại trong list mất O(n). |

## 4.2. Hàng đơn giặt chờ giặt

> Chấm trực tiếp trên file cleanpro/hang_doi.py. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [x] enqueue
- [x] dequeue (gồm trường hợp hàng rỗng và lấy phần tử cuối cùng)
- [x] size

## 4.3. Lịch nhận đồ có nút Hoàn tác

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] huy_nhan
- [x] hoan_tac

## 4.4. Nút Làm lại

> Chấm trực tiếp trên file cleanpro/lich_nhan.py.

- [x] hoan_tac đẩy thao tác vào \_lam_lai
- [x] lam_lai
- [x] dat_nhan, huy_nhan xoá hết các thao tác chờ làm lại

## 4.5. Đệ quy

> Mục a và phần sửa hàm ở mục b chấm trực tiếp trên file cleanpro/de_quy.py.

### b) Mã làm hàm la_doi_xung lỗi

```text
ABBA
```

### b) Tên lỗi Python báo

```text
IndexError: string index out of range
```

### b) Nguyên nhân

Hàm chỉ kiểm tra trường hợp cơ sở len(ma) == 1 mà chưa kiểm tra chuỗi rỗng len(ma) == 0. Khi nhập chuỗi đối xứng độ dài chẵn như "ABBA", cắt ma[1:-1] sẽ ra "" nên gọi ma[0] bị lỗi IndexError.
