# Phân tích lỗi: bảng giá cước theo km

## 1. last() với bảng 4 mức
Với bảng 4 mức giá (size() == 4), last() đang gọi self.get(self.size()), tức là truyền chỉ số 4. Chỉ số này không hợp lệ theo đặc tả vì khoảng chỉ số hợp lệ chỉ từ 0 đến size() - 1 (tức 0 đến 3); mức cuối cùng nằm ở chỉ số 3.

Cách sửa: đổi thành return self.get(self.size() - 1).
## 2. Điều kiện trong _check; vì sao lỗi là list index out of range

| Chỉ số | Đặc tả | _check của mã hiện tại |
|---|---|---|
| -1 |Ngoài phạm vi (IndexError: Chỉ số ngoài phạm vi bảng giá) |Bị chặn (i < 0 đúng) |
| 3 |Hợp lệ (mức cuối của bảng 4 mức) |Cho qua (3 < 0 và 3 > 4 đều sai) |
| 4 |Ngoài phạm vi (IndexError: Chỉ số ngoài phạm vi bảng giá) |Cho qua sai (4 > 4 sai, lọt xuống self._data[4]) |

## 3. _data và size() sau set(1, 11000)
Sau khi gọi table.set(1, 11000) trên mã hiện tại, self._data thành [12000, 11000, 10000, 9000, 8000] và size() trả về 5.Nguyên nhân là self._data.insert(i, value) chèn thêm phần tử mới tại vị trí i thay vì ghi đè self._data[i] = value. Với danh sách có n phần tử, insert(i, value) dịch n - i tham chiếu sang phải (với n = 4, i = 1 là dịch 3 tham chiếu) và có độ phức tạp thời gian $O(n)$.
## 4. Big-O sau khi sửa

| Thao tác | Big-O |
|---|---|
| get |O(1) |
| set |O(1) |
| size |O(1) |
| last |O(1) |

## 5. Vì sao không đọc thẳng _data
Đọc thẳng table._data[-1] phá vỡ tính đóng gói và sự tách biệt giữa đặc tả (ADT) với cấu trúc lưu trữ nội bộ. Nếu nhóm đổi cách lưu trữ hoặc thêm quy tắc kiểm tra chung trong FareTable, các màn hình đọc thẳng _data[-1] sẽ dễ bị sai lệch hoặc lỗi khi bảo trì và mở rộng hệ thống.
## 6. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Sau khi sửa |
|---|---|---|
|Bảng 1 mức: FareTable([15000]), gọi size(), get(0), last(), get(1) |size() == 1, get(0) == 15000, last() == 15000, get(1) báo IndexError: Chỉ số ngoài phạm vi bảng giá |Đúng: trả về 1, 15000, 15000 và ném IndexError("Chỉ số ngoài phạm vi bảng giá") |
|Chỉ số bằng size(): FareTable([12000, 10000, 9000, 8000]), gọi get(4) và set(4, 7000) |Cả hai đều báo IndexError: Chỉ số ngoài phạm vi bảng giá |Đúng: _check(4) chặn và ném IndexError("Chỉ số ngoài phạm vi bảng giá") |
|Chỉ số âm: FareTable([12000, 10000, 9000, 8000]), gọi get(-1) và set(-1, 13000) |Cả hai đều báo IndexError: Chỉ số ngoài phạm vi bảng giá |Đúng: _check(-1) chặn và ném IndexError("Chỉ số ngoài phạm vi bảng giá") |
|Sửa giá mức cuối: FareTable([12000, 10000, 9000, 8000]), gọi set(3, 7500) | size() == 4, last() == 7500, bảng là [12000, 10000, 9000, 7500]|Đúng: gán tại chỗ self._data[3] = 7500, giữ nguyên size() == 4 |
